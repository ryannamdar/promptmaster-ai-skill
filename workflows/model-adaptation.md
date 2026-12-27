# Model adaptation workflow

## 1. Identify the target

Record provider, model name/version, interface, modality, context limits, and available tools. Verify current capabilities in official documentation when they matter.

## 2. Keep the task portable

Write the objective, context, constraints, and output requirements independently of provider-specific syntax.

## 3. Apply documented features

Adapt only where supported, such as:
- System/developer/user message roles
- Structured output or JSON schema
- Tool/function calling
- Image, audio, or video inputs
- Context-window and token limits
- Sampling or reasoning controls exposed by the platform

Do not invent parameters or assume one provider's syntax works elsewhere.

## 4. Preserve behavior

Check that the adapted prompt still has the same goal, safety boundaries, input handling, and acceptance criteria.

## 5. Test separately

Run the same representative cases on each target model. Record model version and settings. Do not assume a prompt that works on one model will behave identically on another.

## 6. Document portability

Label provider-specific sections and retain a model-agnostic fallback where useful.
