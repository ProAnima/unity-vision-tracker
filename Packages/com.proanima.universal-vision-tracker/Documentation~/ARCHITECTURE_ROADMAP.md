# Architecture Roadmap

This roadmap describes the production architecture after removal of the prototype runtime path.

## Current Spine

```text
IVisionFrameSource
  -> VisionPipeline
    -> IVisionRuntimeAdapter
      -> IVisionOutputParser
        -> VisionFrameResult
          -> IOutputReceiver
```

The public result surface is `VisionFrameResult` with `VisionDetection`, `VisionPose`, `VisionMask`, and `VisionClassification`.

Configuration is profile-first:

- `VisionPipelineProfile` selects models and runtime policy.
- `VisionModelProfile` describes model family, runtime kind, schemas, capabilities, thresholds, labels, and governance metadata.
- `VisionProfileValidator` protects runtime startup from incomplete profiles.

## Completed Productionization Increments

- `UniversalTrackerManager` is now a thin MonoBehaviour facade over `VisionPipeline`.
- Frame ingestion uses production `IVisionFrameSource` implementations for webcam, texture, render texture, Unity camera, and video.
- Model execution uses `IVisionRuntimeAdapter` and `IVisionModelAdapter`.
- Unity Inference execution flows through `UnityInferenceRawOutputProvider`, `VisionRawModelOutput`, and parser contracts.
- YOLO-specific handling lives in `YoloModelAdapter` and output parsers.
- Output receivers consume `VisionFrameResult` directly.
- NMS and tracking operate on `VisionDetection`.
- Runtime lifecycle is exposed through `VisionHealthStatus` and started/stopped/degraded/failed/recovered events.
- Model profile validation reports parser selection, missing parser ids, unsupported profile/parser combinations, and output semantic warnings before runtime startup.
- UI Toolkit dashboard construction is split into a builder/theme helper so the receiver focuses on binding runtime state to UI updates.
- UI Toolkit dashboard state binding is split into focused stats and result-list binders with EditMode coverage.
- `UniversalTrackerManager` delegates frame-source creation, profile resolution, output receiver routing, tracking, health event dispatch, and profile-validation logging to focused runtime services.
- Frame source implementations are split into focused runtime files so new camera/video adapters can be added without extending a monolithic source module.
- Editor tooling now uses `Tools/ProAnima Vision/Control Center` as the main entry point, with advanced direct windows under `Tools/ProAnima Vision/Advanced`.
- YOLO pose and segmentation profiles resolve to production parser contracts and have EditMode fixture coverage.
- Prototype Unity Inference smoke MonoBehaviours have been removed from runtime code.
- Prototype model wrappers, direct model factories, result bridges, and old input-provider contracts have been removed from runtime code.
- UI Toolkit dashboard receiver and overlay renderer have PlayMode smoke coverage for runtime visual tree creation and detection/pose/mask element rendering.
- Runtime and editor code now live in an embedded UPM package layout under `Packages/com.proanima.universal-vision-tracker`.
- `VisionPipelineProfile` now carries simple performance/allocation budgets for parser, overlay, tracking, and pipeline stages.
- `Control Center > Open Setup Wizard` creates or updates a scene tracker with profile, source, tracking, and UI Toolkit dashboard wiring.
- Package Manager samples now cover minimal profile-driven setup and dashboard overlay preview without requiring model assets.
- Getting Started documentation now describes the profile-first happy path from install to scene setup, validator use, dashboard feedback, and production checklist.
- Package Manager samples now include YOLO detection, pose, and segmentation model-profile templates with labels and parser schemas.
- Package Manager samples now include an Experimental Scene that validates dashboard rendering with synthetic `VisionFrameResult` data before real model hookup.
- `Tools/ProAnima Vision/Control Center` is now the primary editor entry point for setup, profile creation, validation, docs, and samples.
- Optional module package skeletons now isolate AR Foundation, XR passthrough, MediaPipe, native runtime, and remote runtime work from the core package.
- Profile validation now exposes a concise summary for setup tooling, and the UI Toolkit dashboard surfaces pipeline budget status.
- `Control Center > Compatibility Inspector` summarizes runtime, parser, capability, input, and output-schema readiness for model and pipeline profiles.
- UI Toolkit dashboard status now includes source, model, runtime, budget, health, consecutive errors, and last error details.
- YOLO profile templates now default to GPU runtime backends, and YOLO segmentation parsing rejects rows without an active reconstructed mask contour so debug overlays do not draw boxes for empty segments.
- Dashboard runtime controls now have stable UI Toolkit ids, tooltips, and PlayMode coverage for visualization, threshold, and FPS wiring.
- The default adapter registry intentionally resolves only implemented YOLO/Unity Inference profiles; optional MediaPipe, SAM, native, remote, AR, and XR packages remain extension skeletons until real adapters are added.
- `VisionFrameResult` now exposes optional GPU output handles so future BodyPix/SAM/pose adapters can provide mask `RenderTexture` and keypoint `GraphicsBuffer` data without forcing CPU readback.
- UI Toolkit dashboard overlays now render YOLO detection, pose, and segmentation outputs with stable identity colors, temporal smoothing, short anti-flicker hold frames, corner-accented boxes, readable labels, haloed pose bones/keypoints, and haloed mask contour strokes from `VisionFrameResult`.
- Control Center Quick Start presets now include YOLO Detection/Pose/Segmentation + Video variants that wire the Experimental Scene through a `VideoPlayer` source instead of a webcam.
- Video source setup now creates an optional `VisionVideoPlaylistSource` so users can assign a row of clips/URLs and switch the active `VideoPlayer` input with Previous/Next dashboard controls.

## Next Production Steps

1. Add screenshot-level PlayMode checks for dashboard layout across common viewport sizes.
2. Add scene lifecycle smoke tests for `UniversalTrackerManager` startup, stop, failure, and recovery paths.
3. Add runnable model-profile samples once lightweight model assets with clear redistribution licenses are available.
4. Implement first real optional module integration behind compile symbols.
5. Add richer model-profile samples for additional export layouts once lightweight model assets with clear redistribution licenses are available.

## Extension Rules

- New cameras enter through `IVisionFrameSource`.
- New model families enter through `IVisionModelAdapter`.
- New runtime backends enter through `IVisionRuntimeAdapter`.
- New tensor formats enter through `IVisionOutputParser`.
- New UI/debug surfaces consume `VisionFrameResult`.
- Core runtime must stay vendor-neutral except for isolated runtime adapters.

## Migration Impact

Scenes must be configured with `VisionPipelineProfile` or `VisionModelProfile`. Removed prototype APIs should not be referenced by new scenes, docs, tests, samples, or adapters.

## Brand and themes

Colours, palettes and themes, fonts, motion and icons of Vision Tracker are defined in ProAnima Brand: https://github.com/ProAnima/proanima-brand (local checkout `../proanima-brand`; the repository is private).

- Product in the brand: `vision-tracker` (Vision Tracker), line SDK, accent `#43D9FF`.
- Palettes from the brand catalogue (`palettes` in `tokens/tokens.json`): **proanima**; the default is in bold. Modes: dark.
- In the code on 6 December 2026: one own dark palette in `Runtime/OutputReceivers/VisionDashboardTheme.cs`; nothing is taken from the brand yet.
- Rule: a colour, palette, font, duration or icon changes in the brand first; this repository then takes the generated files from `dist/`. Do not add a palette or a theme here.

## Product standard

Language, statistics and consent, feedback, recommendations of neighbouring products, purchase and licence, updates, About and settings work the same way in every product of the studio: this is the `standard` group of ProAnima Brand (https://github.com/ProAnima/proanima-brand). The checklist of this product is `../proanima-brand/dist/standard/vision-tracker.md`: the rules by area and the state of the code. Shared setting keys, events and ProAnima Hub routes are in `dist/json/standard.json`, shared strings in `dist/l10n/`. More in `AGENTS.md`, section "Product standard".

## Security and stack

Security requirements and the rules for choosing a stack are the same for every product of the studio: the `engineering` group of ProAnima Brand (https://github.com/ProAnima/proanima-brand). Full text: `../proanima-brand/dist/engineering/security.md` and `../proanima-brand/dist/engineering/stack.md`; what applies to this product and which stack is recorded for it is in the sections "Стек" and "Безопасность" of the checklist `../proanima-brand/dist/standard/vision-tracker.md`. Another stack or a new technology is recorded in the brand first. More in `AGENTS.md`, section "Security and stack".
