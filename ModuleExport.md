**Note:** It is strongly suggested that the export feature is used only as a basis for a conversion, manual work will be needed after conversion in the program natively supporting the module format you exported to.

# Flizzer Tracker #

Attempts to export as perfect as possible (since Flizzer Tracker has a lot of klystrack code). The differences may be in volume and filter sound texture which may require further manual adjustment. Samples are converted to 6-bit range 1-bit step DPCM, and due to Flizzer Tracker pitched samples being limited in pitch (from 0 to instrument base note) you may encounter unusual and weird sounds.

Envelope timings may differ, they are exported with minimum difference search algorithm. Vibrato and PWM speeds may differ significantly.