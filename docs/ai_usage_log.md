# AI Assistance

| Work | How AI helped | Example Prompt |
|---|---|---|
| Code review | AI assisted all code reviews before committing. | Review these changes for bugs, edge cases, and consistency with project conventions. Read all of the documentation in ./docs before making a decision. Let's go back and forth on anything you are not clear about. It is better to create a plan that is approved than to create changes. In all things speak directly and do not use highfalutin language. |
| Observation examples | Voice activity detection, speech recognition, and speaker diarization identified speech, transcripts, and speaker turns. These outputs were combined with timestamps and measured signal levels to produce observation examples. | Create a tool that converts conversation audio into JSONL observations with speaker IDs, timestamps, transcripts, and signal levels. |
| Test generation | AI assisted in creating tests for functionality before starting to code and while changing implementation. Tests cover isolated behavior, storage, transport, and recovery. Each test requires review of its inputs and behavioral assertions. | Create tests for the functionality as I implement them |
| Stress Test Case | Generative AI created the [stress test](../scripts/cases/stress.jsonl). | Create tests for the functionality as I implement them |
