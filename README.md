# Prompter

Single-file phone teleprompter. Paste a script, press Start, 3-2-1, it scrolls at a set words-per-minute pace. Script stays in the browser localStorage.

Markup: `# heading`, `**bold**`, `[comment]` (blue, not counted as words; on its own line it is a smaller cue), one Enter = new line with no gap, each empty line = one pause gap; numbers are yellow.

Camera mode (setting "Camera"): front camera under the text with an adjustable dark backdrop; each take is recorded (MP4/H.264, highest resolution the browser gives, high bitrate) and saved via the share sheet ("Save Video").
