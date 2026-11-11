# Privacy

Images are processed in your browser and are never uploaded. This page describes how the code keeps them on your device.

## No server for images

Charcoal is a static site. Processing runs in a Web Worker inside your browser. The image is read with browser APIs and turned into pixels on your device. There is no upload request and no backend that receives images.

Charcoal does not save your image, your settings or your drawing. Closing the tab clears them. Files are created only when you press a download or copy button.

## Model downloads

Two optional features download a model the first time you use them:

| Feature | Model | Size | Source |
|---|---|---|---|
| Remove background | U-2-Net | 176 MB | Hugging Face |
| 3D animation | Depth Anything V2 Small | 27 MB | Hugging Face |

Only the model file is downloaded. Your image is not sent. Hugging Face sees your IP address, as any website would.

Each model URL is pinned to a fixed commit, and the downloaded file is checked against a SHA-256 hash before use. A file that fails the check is rejected. The model is kept in the browser's Cache Storage for this site, so it downloads only once. Clearing the site's data removes it. If storage is blocked, for example in a private window, the model still works but downloads again next time.

The models run in the browser with ONNX Runtime Web, served from the site itself.

## Analytics on the hosted site

The hosted site uses Vercel Web Analytics and Speed Insights to count visits and measure speed, without cookies. They send data only when deployed on Vercel with them enabled for the project. A content or ad blocker will usually stop them.

If you deploy your own copy, remove them from `app/layout.tsx` or update the privacy policy to match your setup.

## Security headers

`vercel.json` sets these headers on every page:

| Header | Value |
|---|---|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |

The full policy is on the site at `/privacy`.
