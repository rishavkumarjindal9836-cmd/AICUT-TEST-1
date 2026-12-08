# AiCUT Studio (Local Founder Test Edition)

AiCUT is your local working AI video editing studio built so you can upload raw clips of any duration, pick an editing style, optionally drop a reference edited video to clone its feel, and test real edited MP4 outputs before scaling into a paid subscription SaaS.

## Quick Start (Zero Coding Needed)

1. Double-click **`start_aicut.bat`** inside this folder (`AiCUT`).
2. Your browser will open **`http://127.0.0.1:8000`**.
3. Drop raw clips, choose an editing style (and optional reference video), and click **Generate AI Edit**.

## Optional: Unlock Gemini AI Director Mode

Out of the box, AiCUT runs **100% locally** using:
- **FFmpeg** (scene cut detection, color & loudness DNA extraction, reframing, rendering)
- **faster-whisper** (local word-level transcription, silence & retake cleanup, synced captions)

To also enable **multimodal visual reference reading & smart narrative hook curation**, click **AI Director Key** in the top-right corner of the website and paste a Gemini API key.

## Scaling From Local Test to Paid Subscription SaaS

Once you test AiCUT on real footage and are happy with the output quality:
1. Replace `data/jobs` local storage with **Cloudflare R2 / AWS S3** direct multipart uploads.
2. Run `engine/` inside cloud worker containers (**Modal / RunPod / AWS ECS**) behind a Redis job queue.
3. Add user auth (**Supabase / Clerk**) and monthly/credit billing (**Stripe / Razorpay**).
