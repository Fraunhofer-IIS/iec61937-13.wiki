

HDMI version 1.4b defines an Audio Return Channel (ARC) in Supplement 2 HEAC 4. The ARC is basically a single IEC 60958 link from the sink to the source device. If an HDMI device supports ARC, it shall support two- channel 16-bit L-PCM audio at sample rates of 32 kHz, 44.1 kHz and 48 kHz defined in IEC 60958-3. Support of other audio formats as defined in IEC 60958-3 or compressed audio as defined in IEC 61937 (all parts) is optional.

HDMI version 2.1 will define an enhanced Audio Return Channel (eARC) that will support bitrates up to 36.9 Mbps.

For the use of MPEG-H via ARC, it is strongly recommended that devices support an ARC channel with 192 kHz sampling frequency enabling HBR transmission with 4 times the basic transmission rate.

ARC uses the channel status bits for signaling of sampling frequency and other properties in the same way as IEC 60958. The audio format (type of used codec etc.) is signaled within the bitstream as defined in IEC 61937.

Since no EDID signaling is available in reverse audio direction, the CEC protocol can be used by the HDMI sink to enquire which audio formats are supported by the source for the reverse direction. This mechanism can also be used if a SPDIF link is used instead of ARC and CEC is available.

Support for this CEC feature is optional, but it is strongly recommended that MPEG-H capable devices using ARC implement this feature.

The sink sends a series of \<request short audio descriptor\> messages and the source replies with descriptors according to CEA 861. See chapter CEC 13.15.3 from supplement 1 of HDMI 1.4b for more details.