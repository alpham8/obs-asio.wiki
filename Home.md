Welcome to the obs-asio wiki!

**Authors:** **Andersama** (lead) and **pkv**

This wiki is based on the [wiki of the original repository](https://github.com/Andersama/obs-asio/wiki) and has
been updated for [this fork](https://github.com/alpham8/obs-asio), which is maintained by
[alpham8](https://github.com/alpham8). Dead links were replaced and the installation and build instructions
were brought up to date.

**OBS Studio 33.1 and later ship native ASIO support**
([obs-studio PR #12733](https://github.com/obsproject/obs-studio/pull/12733)). If you use OBS Studio 33.1 or
newer, try the built-in ASIO source first. This plugin remains available for OBS Studio 28 to 33.0 and for
existing setups.

There are several releases of the plugin with different underlying libraries. The most stable as of writing is the one based on the Juce library as such we've dropped the other libraries.

Source code for all versions of the plugin is available on their corresponding branches of the
[original repository](https://github.com/Andersama/obs-asio). Some plugins here rely on
[openAsio sdk](https://github.com/Andersama/JUCE/tree/open_asio_juce/modules/juce_audio_devices/openasio_sdk)
which expands on [SAR asio sdk](https://github.com/eiz/SynchronousAudioRouter/blob/master/SarAsio/tinyasio.cpp)
to be fully GPL compliant. Since October 2025 Steinberg's own ASIO SDK is also available under the GPLv3
([Steinberg: About ASIO, open source license variant](https://www.steinberg.net/developers/asiosdk-open/)).

To download the plugin, check the [Release section](https://github.com/alpham8/obs-asio/releases).
For further instructions, check this wiki.

## Limitations
**Note**: it is a common complaint that this plugin should capture asio device outputs. Since asio devices don't copy over output buffers between applications what you'd expect to capture on output channels are normally inaccessible, with the rare exception of hardware implemented loopback channels. This may be confusing and frustrating because applications which list output channels like daws often make it seem these channels are available to route audio between applications (and we agree), however the usual experience is that these channels are usually 0'd out so that applications like daws can write audio to the device. There are work arounds though if you absolutely need them, check the Wiki section for an example with reaper [Capturing Mixes](https://github.com/alpham8/obs-asio/wiki/3.-Capturing-mixes). The short version is you'll likely need a virtual asio device, these software implemented devices will usually allow you to route your own audio as though it were an input channel, effectively making a mock loopback channel.
