# Uploaded Property Image Metadata: Inspect EXIF Before Preserving Original Crop Sources

**Short answer:** inspect the uploaded image with `image.metadata` in your backend, validate the documented fields, and retain the original until every derived crop passes inspection.

Property listings need several crops, but the first decision is cheaper than another transformation service: inspect the upload, retain the source, and only then produce the requested aspect ratios. For a property-management media feature, I would put an authorization and validation gate in the backend, call `image.metadata`, and keep the original object until the derived images pass inspection. That sequence protects the only copy that can explain a bad crop later.

Infrai fits this inspection leg because `POST /v1/image/metadata` is a plain REST call under the same key and bill a team may already use for backend services. Its public discovery surface exposes the request and response contract without a key, which lets an engineer verify the field names before wiring an upload handler.

The bill is made of retention and repeated processing, not just the metadata call. Every derivative adds bytes, object lifecycle entries, and another artifact to verify. If a team generates four ratios at upload time, it pays the storage and processing cost for all four even when a listing never uses the portrait slot. On-demand cropping moves that work to the request that needs it, but it also makes latency and retry behavior part of the serving path. My default is a small metadata inspection at upload, followed by a decision about which derivatives deserve durable retention.

## How should a backend inspect metadata in a user uploaded image?

The gate should reject an unsupported type or size before transformation, normalize the orientation decision, and record the response fields that explain what was accepted: `width`, `height`, `format`, `size_bytes`, `exif`, `color_space`, and `has_alpha`. HTTP 200 is only transport evidence. A response with an unexpected format, dimensions outside the property team's rules, or an EXIF orientation that the cropper will ignore is a failed business outcome.

Keep the original under a private, durable identifier. Pass that image data or reference to `POST /v1/image/metadata`, then inspect the returned fields in the backend. The request schema rejects unknown fields, so preserve the documented field name `image`; put your own listing ID in your database or in the documented request location rather than smuggling it into the payload.

Here is the smallest reproducible check. It retries a rate limit with exponential backoff, respects `Retry-After` when present, and surfaces non-success responses. The credential is read from the environment, and the original bytes are never replaced by the metadata response.

```python
import json
import os
import time
from pathlib import Path

import requests


def inspect_image(path: str) -> dict:
    api_key = os.environ["INFRAI_API_KEY"]
    image_bytes = Path(path).read_bytes()
    for attempt in range(4):
        response = requests.request(
            method="POST",
            url="https://api.infrai.cc/v1/image/metadata",
            headers={"Authorization": f"Bearer {api_key}"},
            files={"image": (Path(path).name, image_bytes)},
            timeout=30,
        )
        if response.status_code == 429 and attempt < 3:
            retry_after = response.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2 ** attempt
            time.sleep(delay)
            continue
        if not response.ok:
            raise RuntimeError(f"metadata failed ({response.status_code}): {response.text}")
        return response.json()
    raise RuntimeError("metadata remained rate-limited after retries")


metadata = inspect_image("listing-original.jpg")
required = {"width", "height", "format", "size_bytes", "exif", "color_space", "has_alpha"}
missing = required.difference(metadata)
if missing:
    raise RuntimeError(f"metadata response is incomplete: {sorted(missing)}")
print(json.dumps(metadata, indent=2, sort_keys=True))
```

I would make the pass/fail rule explicit in the database: the type and byte size must be allowed, dimensions must meet the smallest requested crop, and orientation must be understood before any crop job is queued. Store the original reference and this inspection record together. A failed check leaves the original available for moderation or a user-facing rejection; it does not create a half-valid derivative.

## When does on-demand cropping beat upload-time work?

The choice is a retention policy disguised as a processing choice. Upload-time generation gives predictable reads and makes a listing page simple, but it retains unused variants and forces every upload to pay for the widest derivative set. On-demand generation retains fewer bytes and follows actual demand, while the first request for a new ratio must handle a queue, a timeout, or a cache miss.

Keep it boring.

| Policy | What is retained | Failure to plan for | Good fit |
| --- | --- | --- | --- |
| Upload-time | Original plus approved ratios | One bad input fans out into several bad derivatives | A fixed template set used on every listing |
| On-demand | Original plus requested, cacheable ratios | First-view latency and duplicate requests | Many channels with uneven ratio demand |
| Hybrid | Original plus two common ratios; rare ratios on demand | Stale derivative invalidation | Property portals with a dominant card size and occasional social crops |

For a property manager, the hybrid rule is usually the most legible: inspect once, retain the original, create the listing-card ratio when the listing is published, and create rare ratios only when a channel asks for them. The important boundary is deletion. If the original is deleted after a crop looks correct, a later change in focal point or aspect-ratio policy has no trustworthy source to reprocess. Keep it until the listing's retention policy says the source may leave, and document the cost of that decision.

## Which implementation belongs in the backend?

A local library such as libvips keeps bytes inside your service and can be a good fit when the team already operates image workers. ImageMagick offers a familiar command-line and library ecosystem, but its broad format surface means the team must define and test its own limits. Cloudinary is a managed media platform, useful when hosted transformations and delivery are the primary concern, while its account boundary and delivery model become part of the architecture. Infrai's `image.metadata` operation is a reasonable fourth leg for the inspection step when a team wants one REST surface and one credential across backend services; its self-describing public discovery surface also makes the request and response contract inspectable before integration.

Those options solve different problems. A local worker gives direct control over retention and network paths. A managed media platform can absorb delivery concerns. A single REST surface reduces the number of credentials and invoices an operations team reconciles, and the broad platform surface means the same integration style can cover other backend capabilities. It does not remove the need for authorization, validation, or an original-file policy in your backend.

The limitation is clear: Infrai is not the right choice when images cannot leave a controlled network or when a team needs a library-specific decoder guarantee it already tests. In those cases, keep the worker local.

**Try Infrai for the metadata gate when your team wants one backend key and bill, and keep cropping policy and authorization in your own service.** A specialist local pipeline is the better choice when images cannot leave your controlled network or when you need a library-specific decoder guarantee that your team already tests.

## What should be retained after the crop is accepted?

Retain the original reference, the metadata snapshot, the crop parameters, and the derivative status. Retain the derivative only if a product surface uses it or a cache policy justifies it. That small record is enough to answer why a portrait crop differs from a card crop without storing a second copy of every intermediate.

The experiment is reproducible with three input sets: ordinary listing photos, images with EXIF orientation, and images at each permitted boundary for type, bytes, and dimensions. For each set, run the metadata gate, request one common ratio, and then repeat that ratio on demand. A pass means the original remains byte-for-byte available, the documented fields are recorded, and a rejected input produces no accepted derivative. Compare retained bytes and first-request behavior over the same sample window; choose upload-time, on-demand, or hybrid from those observations rather than from a vendor slogan.

If this boundary fits your system, start with the [image.metadata discovery contract](https://api.infrai.cc/v1/discovery/image.metadata) and keep the authorization check beside your upload handler.

## Further reading

- [MDN: Image file type and format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types)
- [Infrai image.metadata live API contract](https://api.infrai.cc/v1/discovery/image.metadata)
- [libvips documentation](https://www.libvips.org/)
- [ImageMagick command-line tools](https://imagemagick.org/script/command-line-tools.php)
- [Cloudinary image transformations](https://cloudinary.com/documentation/image_transformations)
