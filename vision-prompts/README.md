# iOS image questions and visual decisions

These complete workspaces follow public catalog 1.3.0 and Blockly 11.2.2. The catalog's `editorCommit` records base `c3ef4a9`; the block release is `6c54368` and the four-language documentation release is `859bf44`.

| Workspace | Behavior | iOS execution requirements |
| --- | --- | --- |
| [llm-image-question.xml](llm-image-question.xml) | Capture one photo, ask the configured model to describe it, then show the LLM reply as a screen notice. | Compatible `sendLLMImageRequest` bridge, configured local vision-language model and camera permission. |
| [visual-decision.xml](visual-decision.xml) | Capture one photo and compare Stop, Proceed and Wait descriptions. A native result window displays the recommendation and candidate scores. | Validation App with `previewVisualDecision`, `V7RC_DECISION_QA`, MediaPipe Decision Maker and EmbeddingGemma 2 Vision 440M. |

Import the complete XML in the website or a compatible App. Configure the required model in the App and grant camera permission. Frame the scene before pressing Run. Each run opens the camera, waits 1500 ms and requests one photo. Increase the example delay if the target camera needs more time. The image is submitted from the asynchronous photo callback. First model use may require a download; offline inference requires a verified local installation.

Edit `QUESTION` to change the image question. For the decision example, edit `TASK` and the list connected to `OPTIONS`; keep 2 to 8 distinct action descriptions. Its current purpose is previewing native results. It exposes no Blockly result callback and sends no vehicle control commands.

Local validation completed browser import, export and re-import, JavaScript syntax checks, and mocked photo callbacks and payload checks. These two sample workspaces have not been verified with real camera capture or model inference on the target iOS App. Importing an XML into an older App does not establish that its native bridges can execute it.

[繁體中文說明](https://blocky.v7rc.io/docs/index.html#vision-ios) · [简体中文说明](https://blocky.v7rc.io/docs/index.zh-Hans.html#vision-ios) · [English guide](https://blocky.v7rc.io/docs/index.en.html#vision-ios) · [日本語ガイド](https://blocky.v7rc.io/docs/index.ja.html#vision-ios)
