Welcome to the Pink wiki!

Current Todos:

**Engine**
* Finish with-buffer macro
* Implement oversampling macro
* Samples
  * Load sample into doubles-array table
  * Implement table reader function (same as oscillators but use playback speed instead of freq?)
  * Implement disk streaming playback function
  * add :num-channels option to oscillator functions, or create new versions of oscillator functions for multi-channel wave tables
* engine->disk
  * Create asynchronous audio file writing functions that will write audio header on close

**Synthesis**
* implement phase distortion synthesis functions
* implement frequency modulation synthesis functions
* translate Van Duyne piano from Common Lisp Music
* implement vco2 opcode from Csound
* implement moogladder opcode from Csound
