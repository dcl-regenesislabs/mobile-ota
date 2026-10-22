# halloween-corrupt-audio (QA fixture, not a real season)

`discover-ambient.mp3` here is random bytes, not a real mp3 — on purpose. Point
`seasonal-skin-key` at `halloween-corrupt-audio` to test the "wrong-format audio" path: the
overlay should still show, and music should be left exactly as it was (the client treats an
undecodable file as a failed fetch, not a silent stream).
