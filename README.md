# ACE Music for CrewAI

Install from a source checkout with `pip install .` and set `ACEDATACLOUD_API_TOKEN` to your private [application key](https://platform.acedata.cloud/console/applications).

```python
from acemusic_crewai import tools

# Supply tools to a CrewAI Agent with Agent(..., tools=tools).
```

The package exposes native tools for ideas, custom lyrics and titles, reference MP3 import, cover, two-reference mashup, lyrics, and task retrieval. Each paid operation is attempted once. Save the task ID and call `acemusic_get_task` with that ID until the group reaches a terminal state. Use completed tracks from the returned task. [API contract](https://github.com/AceDataCloud/ACEMusicAPI) · [中文](readme/README_zh_Hans.md)

## Distribution

The [v0.2.0 author release](https://github.com/AceDataCloud/ACEMusicCrewAI/releases/tag/v0.2.0) provides the wheel and source archive. Install the wheel with `python -m pip install https://github.com/AceDataCloud/ACEMusicCrewAI/releases/download/v0.2.0/crewai_acemusic-0.2.0-py3-none-any.whl`.

GitHub release tags build and attach the distributions after offline tests pass. Use the reviewed manual PyPI workflow to upload the exact release files through the configured publisher and verify their public hashes.

Reference asset tools require `acedatacloud>=2026.11.29.0`, which this package installs. Import a MIDI file or video, save the original task ID, and pass the delivered asset ID and type to v1.1 idea generation. Existing image assets can be retrieved or listed for free. Image imports and new image-based song requests temporarily return HTTP 503.
