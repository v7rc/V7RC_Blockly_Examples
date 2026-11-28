# V7RC native runtime notes

## Camera and drawing

- `v7rc_camera_take_photo` requests the App's camera image. Pair it with the top-level `v7rc_screen_capture_feedback` event and its `DO` statement. The current generator binds the received image to the fixed `screen_image_data` variable of Blockly type `String`. Declare a variable with that name and type when reading it. The separate screen-capture action may include App UI.
- Use `v7rc_show_canvas_layer` before drawing into the same layer. The tested iOS layout starts with its drawing layers hidden. Use the App model and camera permissions appropriate to the requested runtime.
- Treat millisecond delays as timing choices that may need target testing. In the tested iOS workflow, opening the camera and immediately starting detection can race camera initialization.

## Object detection

- `v7rc_ai_object_detection_enable` uses the App's object-detection model catalog. Use the catalog's `__none__` placeholder if the user has not selected a real model, and tell them to select one in the App. Never invent catalog entries.
- `v7rc_receive_ai_parse_each_item` supplies fixed Blockly `String` variables `ai_object_id`, `ai_object_type`, `ai_object_location_x`, `ai_object_location_y`, `ai_object_width`, `ai_object_height`, and `ai_object_confidence`. Coordinates, index, dimensions, and confidence are numeric in the generated callback. The separate top-level `v7rc_receive_ai_data` callback exposes the fixed count `ai_qty`.
- The inspected runtime calls the per-item handler first, with an index starting at zero, then the whole-frame handler. For overlays, clear on the first item before drawing, and also clear in the whole-frame handler when the count is zero. Confirm that the target App actually sends empty-frame events.
- To format confidence from a fraction as one decimal place in percent using stock blocks, round confidence × 1000 to integer tenths, divide by ten and floor for the whole part, and use `math_modulo` for the final digit. Join the name, decimal separator, digit, and percent sign.
- The [published object detection example](https://github.com/v7rc/V7RC_Blockly_Examples/tree/main/camera-object-detection) contains the complete percent-formatted XML and two diagnostic workspaces.

## Microduck

- Use the camera callback to verify image capture before adding image AI or SRT motion. The App bridge, model service, and robot or simulator can fail independently. Verify the requested control profile and timing in the target environment. Keep simulator navigation results separate from physical-device acceptance.


## iOS 語音對話

Catalog 1.3.0 declares `v7rc_voice_recorder_enable.MODE` with `ONCE`, `CONVERSATION` and `CONVERSATION_CANVAS`. Use the live catalog and confirm that the target App supports the selected mode. The shipped [v3 and Canvas v4 examples](../../../../voice-chatbot/README.md) provide editor-verified references for `CONVERSATION` and `CONVERSATION_CANVAS`. Older editor exports can drop the field. Preserve it during upload and validate against the target App’s bundled editor.


## iOS image questions and visual decisions

- `v7rc_llm_image_request` has String inputs `QUESTION` and `IMAGE`; it generates `sendLLMImageRequest(question, image)`. Use an iOS App exposing that bridge and an installed, configured local model that accepts images. The existing top-level `v7rc_llm_assistant_feedback` event stores replies in the fixed String variable `llm_feedback`; its `DO` statement can display the reply with `v7rc_set_notice.NOTICETEXT`.
- `v7rc_visual_decision` has String inputs `TASK`, `IMAGE` and Array input `OPTIONS`; it generates `previewVisualDecision(task, image, options)`. Supply 2 to 8 distinct action descriptions. The iOS validation App uses `V7RC_DECISION_QA`, MediaPipe Decision Maker and EmbeddingGemma 2 Vision 440M. The native window previews a recommendation and candidate scores. This preview provides no vehicle control or Blockly result callback; do not use a score as a motion command or promise a returned Blockly value.
- Connect `IMAGE` to `screen_image_data` inside the photo callback, after camera capture has completed. Preserve the String variable declaration. The shipped examples open the camera, wait 1500 ms, request one photo, then submit it from `v7rc_screen_capture_feedback.DO`. Treat 1500 ms as an example delay to verify on the target phone.
- Native toolbox visibility depends on bridge support or the visual-decision capability flag. Registration and website XML editing do not establish App execution support. The first model use may need a download; verified local installation is required for offline inference.
- Use the [two complete vision workspaces](../../../../vision-prompts/README.md) or their public documentation copies. They passed local browser import, export and re-import, JavaScript syntax and mocked image callback/payload checks. These two XML workspaces still require camera and model verification in the target App.
