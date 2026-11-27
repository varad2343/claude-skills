---
name: "blender-image-to-3d"
description: "Turn one photo, or 2–4 photos of the same object from different angles, into a textured 3D model with the Meshy API and import it into Blender."
---

# Image to 3D (Meshy → Blender)

Use when the user wants a photo turned into a 3D model ("make this 3D", "3D model from these photos"). One image → single-image endpoint. 2–4 images of the SAME object → multi-image endpoint, which gives more accurate geometry.

## Prerequisites

- A Meshy API key in the `MESHY_API_KEY` environment variable on the machine making the calls. Never write the key into files, prompts or chat. If it's missing, ask the user to set it.
- Blender open with the Blender connector working.
- Images: local .jpg/.jpeg/.png paths or public URLs.
- Meshy generation costs credits. Say so once before starting a texture-enabled job.

## Where to run the API calls

api.meshy.ai is usually blocked from the cloud workspace shell. Run the requests on the user's computer: from Python inside Blender (execute-code tool, `urllib.request`), or from the user's shell if one is available. Downloading the GLB on that same machine also keeps the file local for import.

## Step 1 — Build the payload

```python
import base64, json, os, urllib.request

def to_data_uri(path):
    ext = path.rsplit('.', 1)[-1].lower()
    mime = 'image/jpeg' if ext in ('jpg', 'jpeg') else 'image/png'
    with open(path, 'rb') as f:
        return f'data:{mime};base64,' + base64.b64encode(f.read()).decode()

images = [to_data_uri(p) for p in IMAGE_PATHS]   # or public URLs
KEY = os.environ['MESHY_API_KEY']
BASE = 'https://api.meshy.ai/openapi/v1/'

if len(images) == 1:
    endpoint = 'image-to-3d'
    payload = {'image_url': images[0]}
else:
    endpoint = 'multi-image-to-3d'
    payload = {'image_urls': images[:4]}

payload.update({
    'ai_model': 'meshy-6',
    'enable_pbr': True,
    'should_texture': True,
    'should_remesh': True,
    'topology': 'quad',
    'target_polycount': 30000,
    'target_formats': ['glb'],
})
```

## Step 2 — Create the task

```python
req = urllib.request.Request(BASE + endpoint, data=json.dumps(payload).encode(),
    headers={'Authorization': f'Bearer {KEY}', 'Content-Type': 'application/json'}, method='POST')
task_id = json.load(urllib.request.urlopen(req))['result']
print(task_id)
```

## Step 3 — Poll

GET `BASE + endpoint + '/' + task_id` with the same header, every 10 s (single image) or 15 s (multi). Keep each tool call short: one poll per call, not a long blocking loop inside Blender.
- `PENDING`: queued (`preceding_tasks` = queue position)
- `IN_PROGRESS`: check `progress` %
- `SUCCEEDED`: `model_urls.glb` holds the download link
- `FAILED`: report `task_error.message`

## Step 4 — Download and import

```python
import bpy, os, urllib.request
out_dir = os.path.expanduser('~/Desktop/Blender Models'); os.makedirs(out_dir, exist_ok=True)
glb = os.path.join(out_dir, NAME + '.glb')
urllib.request.urlretrieve(GLB_URL, glb)
bpy.ops.import_scene.gltf(filepath=glb)
imported = bpy.context.selected_objects
print([o.name for o in imported])
```

Only clear the scene if the user asks. Otherwise import next to the existing content. Then add a simple area key light if there are no lights, switch the viewport to Material Preview, frame the object and send a screenshot.

## Options

| Option | Default | Notes |
|---|---|---|
| `ai_model` | meshy-6 | meshy-5, meshy-6, latest |
| `model_type` | standard | `lowpoly` for clean game meshes (single image) |
| `topology` | quad | quad / triangle |
| `target_polycount` | 30000 | 100–300,000 |
| `symmetry_mode` | auto | off / auto / on |
| `pose_mode` | "" | `a-pose` or `t-pose` for characters you'll rig |
| `remove_lighting` | true | textures without baked lighting |
| `image_enhancement` | true | multi-image only |
| `target_formats` | [glb] | glb, obj, fbx, stl, usdz, 3mf |

## Tips for better results

Use front, back, left and right shots with the same lighting on a plain background. Past 4 images adds little. Every image must show the same object.

## Errors

- 400: bad image count (1–4), bad format or unreachable URL
- 401: bad or missing key
- 402: not enough Meshy credits. Tell the user.
- 429: rate limited. Wait and retry once.
- Blender connector disconnected: ask the user to reopen Blender or reconnect.

Afterwards, offer the `blender-product-studio` polish or a camera animation as a next step.