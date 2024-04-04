# About
The **[iec61937-13][]** repository provides a command-line program as an example to decode IEC61937-13 data bursts to MPEG-H Audio bitstream.

The example program:
- takes an IEC raw data file, containing the IEC61937-13 data bursts, as input and extracts the MPEG-H Audio frames.
- stores the decoded MPEG-H Audio frames into a MP4 file (using the **[mmtisobmff][]** project).

![img_iec61937-13_decoder.png](img_iec61937-13_decoder.png){width="70%"}


# How to build

To build the IEC61937-13 decoder command-line example program set `iec61937-13_BUILD_BINARIES` variable while configuring the project using CMake :
  ```
  $ cmake -S iec61937-13 -B build -DCMAKE_BUILD_TYPE=Release -Diec61937-13_BUILD_BINARIES=True
  ```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If build process is successfully finished, the IEC61937-13 decoder command-line tool **iec61937-13_decoder** can be found:
- in the _build/bin_ folder
- in the _build/bin/Release_ folder on Windows

# Usage
  ```
  $ build/bin/iec61937-13_decoder <path to input file> <path to output file> <swap byte order flag>
  ```

<dl>
  <dt><strong>&lt;path to input file&gt;</strong></dt>
  <dd>relative or absolute path to an input IEC raw file containing IEC61937-13 data bursts to decode.</dd>
  <dt><strong>&lt;path to output file&gt;</strong></dt>
  <dd>relative or absolute path to an output file which will contain the extracted MPEG-H Audio frames as MP4 file (in MHM1 format).</dd>
  <dt><strong>&lt;swap byte order flag&gt;</strong></dt>
  <dd>allows to pairwise swap the IEC data burst input (1 to swap pairwise, 0 to keep the byte order)</dd>
  <dd>NOTE: the default byte order is Big-Endian</dd>
</dl>

# Testing

To test IEC61937-13 decoding with the provided command-line program example or with your own implementation please use an IEC encoded file using the [IEC61937-13 encoder](IEC61937-13-encoder-example)

Example to decode the output file from [IEC61937-13 encoder](IEC61937-13-encoder-example) example:
  ```
  $ build/bin/iec61937-13_decoder out.raw out.mp4 0
  ```
Example above:
- takes the _out.raw_ item as input.
- keeps the byte order (no byte swapping)
- writes the extracted MPEG-H Audio frames to _out.mp4_ file in MP4/MHM1 file format.

You can verify the decoding:
- using the [MPEG-H decoder][decoder]


[iec61937-13]: https://github.com/Fraunhofer-IIS/iec61937-13
[mmtisobmff]: https://github.com/Fraunhofer-IIS/mmtisobmff
[decoder]: https://github.com/Fraunhofer-IIS/mpeghdec/wiki/MPEG-H-decoder-example
