# WirePlumber rules

Generated per machine by `packaging/session/gen.py`. Each `60-sgv2-<machine>.conf`:
- loads the speaker graph's optional WirePlumber linking hook (`sgv2-speaker-target.lua`) so WirePlumber never picks `sgv2.speaker.*`, `sgv2.sense.*`, or `sgv2.hold.*` as a stream target;
- disables WirePlumber's own nodes for the speaker and sense PCMs, so no other rule can make a second path to the amps;
- puts the machine's voicing in front of the protect stage, without hiding it, so the session helper can see the stage's ports.

Each `61-sgv2-mic-<machine>.conf` (machines with a microphone array) disables WirePlumber's own node for the array's PCM, to which aurora-audio attaches its microphone filter. `speakerguardd-provision` writes it at runtime, together with `../pipewire/sgv2-mic-<machine>.conf`, only while this Mac's microphone blob is valid; see `../pipewire/README.md`.

Provisioning also writes the microphone's optional WirePlumber hook script beside the chain. When the lid closes, an application that named the processed mic can temporarily use a headset; the linking hook clears a stale selection flag before WirePlumber treats the headset as the application's explicit choice, so opening the lid restores the named source through normal linking policy while a user who moved the stream through metadata keeps that choice. The same script also normalizes mismatched `channelVolumes` counts on the mono processed source (`sgv2.mic.<machine>`) back to `audio.channels` (1) without touching mute, avoiding WirePlumber's stereo fallback on an idle node with no negotiated `Format` and healing stale 2-element `stream-properties` entries.
