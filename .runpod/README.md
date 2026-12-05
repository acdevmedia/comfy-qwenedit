![Qwen Image Edit 2511 for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfy-qwenedit/develop/docs/banner.png)

**Edit a photo by describing the change.** "Put her on a rainy street at night." "Swap the jacket for the one in image 2." This listing runs Qwen-Image-Edit-2511 in ComfyUI. It keeps faces and identities consistent and combines up to three pictures. Everything installs itself.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This Hub listing sets it up for you. You pay while it runs, so **Terminate** it when you're done.

**No account needed.** The model is free (Apache 2.0) and ungated.

## Start in 4 steps

1. Click **Deploy**, pick the **Pod** option, choose a **48 GB** GPU (L40S, A40 or RTX A6000) and keep the **200 GB** disk.
2. Open the Pod's **Logs**. The first start downloads about **31 GB** of models.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8000 (ComfyUI)**.

## Make your first edit

| Workflow | Pictures | Use it for |
|---|---|---|
| **01 Lightning Edit** ⭐ | 1 | fast edits in 8 steps, start here |
| 02 Lightning Edit Multi Image | up to 3 | combining people, clothes or places |
| 03 Standard Edit | 1 | big changes like a new location (slower, 40 steps) |
| 04 Standard Edit Multi Image | up to 3 | the same, with several pictures |

1. Upload your photo in the image loader.
2. Describe the **change**, not the whole picture, and say what should stay the same.
3. Click **Run**.

**A good prompt:** *"Change the location to a golf course at night with floodlights. Relight the person to match. Keep their face, pose and clothing exactly as they are."* With several pictures, refer to them by number: "the woman from image 1".

Portrait photos stay portrait. The seed changes every run; fix it to repeat an edit.

## Save your images

- Right-click a result and choose **Save Image**.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **This model edits; it doesn't create from nothing.** Make a picture with the Z-Image, FLUX or Ideogram templates, then edit it here.
- **Lightning not good enough?** Try a few seeds, then use Standard.
- **Faster downloads:** add a Hugging Face **Read** token as the Runpod secret `HUGGINGFACE_TOKEN`. It's optional.
- **Connect shows 403?** Open `https://<your-pod-id>-8000.proxy.runpod.net` in a new tab.

## Serverless (advanced)

You can also deploy this listing as a **Serverless** load-balancer endpoint instead of a Pod. Set minimum and maximum workers to **1** so uploads and the queue stay on one worker, and send your Runpod API key in the `Authorization` header. For use in a browser, a Pod is much simpler.

📖 **Full guide** (settings, prompting, how it's built): [github.com/acdevmedia/comfy-qwenedit](https://github.com/acdevmedia/comfy-qwenedit)
