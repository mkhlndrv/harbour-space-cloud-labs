# Image processing pipeline

A Colab notebook that takes images from a GCS bucket and runs them through four small steps. For every image under `source/` it generates a 15-minute signed URL, a Pillow thumbnail, format conversions to WEBP and PNG, and a set of Cloud Vision labels with bounding boxes. Each run also writes a `manifest.json` summarising what was processed.

The bucket layout is `source/` at the top, then everything else lands under `processed/<date>/` split into `thumbnails/`, `converted/`, and `vision_labels/`. Re-running on the same day overwrites the day's output; older days stay untouched. Source images aren't modified.

To run: copy `.env.example` to `.env` and fill in `PROJECT_ID`, `BUCKET`, and `SIGNER_SA`. On Colab, upload the `.env` (file panel or `files.upload()`) before running the first cell.

Two things tripped me up the first time. Signing URLs from Colab needs a dedicated service account with a private key — the user credentials Colab gives you don't have one, and IAM `signBytes` refuses to sign on behalf of personal Gmail accounts, so impersonation isn't a workaround. The `SIGNER_SA` env var is for that. Second, Colab API calls default to a hidden quota project that doesn't have any of the APIs you need enabled, so anything calling Vision or signed-URL APIs has to construct its client with `quota_project_id=PROJECT_ID` or it'll fail with a confusing permission error.
