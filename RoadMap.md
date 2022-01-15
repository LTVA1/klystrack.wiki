## Future plans

- ~~additive mode for current 2-op fm synth~~ done in v0.4
- 4-op fm synth with all 12 algorithms I've found. If algorithm is from OPL3 or Sega chip special tip emerges. Each op has its own macro, filter, envelope, etc. Filter of the main instrument filters overall output of the 4-op stack AFTER individual ops' filters. 
- commands for setting start and end points of the sample from instrument macro (the result is you can use less samples, e.g. use sine and make lower half sine and upper half sine from the same sample for different instruments) 
- Song info or song comment (separate window with arbitrary amount of text as in e.g. Impulse tracker)
- Oscilloscope in instrument editing window which shows current waveform produced by instrument
- ~~Exponential wave in wavegen (mainly for OPL3)~~ done in v0.3
- DPCMator in wavegen (convert any sample into DPCM NES format (only 1 step up or down for each step, 6-bit resolution) and save as 8-bit PCM sample) 
- ~~Killing duplicate samples and relinking instruments to remaining 1 sample (useful for imported xms and its, combined with klystrack's sample compression it would give huge (or not) size reduction)~~ done in v0.5
- ~~saving wavegen settings as sort of "synth patches"~~ done in v0.3
- ~~moving klystrack config file from C:/Users/%USERNAME% to app folder which would make app portable~~ done in v0.4
- .vgm file export (oh god it will be crazy)