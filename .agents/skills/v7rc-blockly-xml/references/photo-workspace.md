# iOS Photo Workspace

Use these workspace examples with a V7RC iOS app that exposes `photoWorkspaceAction` and `photoWorkspaceReply`. The web editor supports XML authoring for this workflow.

- [Camera, crop, and image question](../../../../photo-workspace/photo-workspace-camera.xml) opens the camera, waits for a frame, checks `OK` in the capture and crop `DO` callbacks, then previews the crop on Canvas 0 and sends its Base64 JPEG to the configured local vision model. Adjust the startup delay for the target camera.
- [File, image groups, and Photos](../../../../photo-workspace/photo-workspace-file.xml) opens the iOS file picker, displays the image in the default group and twice in the same dynamically named group on Canvas 1, explicitly saves one original to Photos, then removes the named group. The default group remains visible.

Read the live catalog first. When it lacks the `v7rc_photo_workspace_*` entries, use the [bundled supplement](photo-workspace-catalog.json) for these nine types alongside the live catalog for other types. It comes from catalog 1.4.0 for main-v2 editor `f4e654a`, using Blockly 11.2.2.

Use `LAYER` as a field set to `0` or `1`. Use `IMAGE_LAYER` as a String value input for draw and remove. A disconnected input uses `default`. Use the same layer and group ID to remove all images in that group. Crop uses top-left image pixels, whereas draw uses Canvas coordinates. Crop, draw and save use the original image when their `IMAGE` input is disconnected. Read the operation status and the original or cropped Base64 JPEG in the operation's completion path.
