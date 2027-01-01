# DVB-T transmitter and receiver in GNU Radio

A software DVB-T chain that takes an MPEG-2 video file, turns it into an 8K-mode OFDM signal, and decodes it back to video.

Lab mini-project for the *SDR-based Design for RadioCom* course at USTHB, by **Nassim Aoues** and **Yanis Bouazzi**.

![Received 16-QAM constellation](images/constellation-16qam.png)
*16-QAM constellation from our combined transmit and receive flowgraph: 16 clear clusters.*

## Settings

| Setting | Value |
|---|---|
| Mode | 8K (8192-point FFT, 6817 active carriers, 6048 carrying data) |
| Constellation | 16-QAM |
| Inner code | Convolutional, rate 2/3 |
| Outer code | Reed-Solomon (204,188), shortened from (255,239) |
| Guard interval | 1/32 (256 samples) |
| Bandwidth | 4 MHz, sample rate 4 MHz × 8/7 ≈ 4.571 Msps |
| Centre frequency | 2.48 GHz |

The 4 MHz bandwidth and 2.48 GHz frequency are lab choices. Broadcast DVB-T uses wider channels in the VHF and UHF bands.

## How it works

**Transmitter:** video file → energy dispersal → Reed-Solomon encoder → convolutional interleaver → inner coder → bit and symbol interleavers → 16-QAM mapper → pilots and OFDM → cyclic prefix → I/Q file

![Transmitter flowgraph](images/transmitter.png)

**Receiver:** I/Q file → symbol synchronisation → FFT → equalisation using the pilots → 16-QAM demapper → deinterleavers → Viterbi decoder → Reed-Solomon decoder → descrambler → video file

![Receiver flowgraph](images/receiver.png)

## Tests

1. **File loopback:** the receiver reads the I/Q file written by the transmitter. There is no noise or multipath, so any error comes from the chain itself.
2. **Combined flowgraph:** transmitter and receiver in one window, with gain controls.
3. **Radio hardware:** a USRP B210, with one antenna on TX/RX and one on RX2.

We checked the output for MPEG sync bytes every 188 bytes, then played the recovered video. We did not measure bit error rate against signal-to-noise ratio, which would be the next step.

## Run it

You need GNU Radio 3.10 with `gr-dtv`, and FFmpeg to prepare a video.

1. Create the input video in the `flowgraphs` folder:
   ```bash
   ffmpeg -i video.mp4 -c:v mpeg2video -b:v 3M -c:a mp2 -b:a 192k -muxrate 5000000 input.ts
   ```
2. Open `dvbt_tx_8k.grc` in GNU Radio Companion and run it from that folder. The video loops, so stop it after a few seconds: the I/Q file grows quickly.
3. Run `dvbt_rx_8k.grc`, then play `reception_output.ts`.

`output_received.ts` holds I/Q samples, not video. We kept the name used in our report.

## About the flowgraphs

These two files were rebuilt from the settings and screenshots in our report, because the original project files were not kept with it. They have been checked against the GNU Radio 3.10 block definitions, but **this rebuilt version has not been run yet**. The USRP and combined flowgraphs are not included.

They are based on the `dvbt_tx_8k.grc` and `dvbt_rx_8k.grc` examples in [GNU Radio's gr-dtv](https://github.com/gnuradio/gnuradio/tree/maint-3.10/gr-dtv/examples). We changed the constellation, bandwidth and frequency, and replaced the radio output with a file so the chain runs without hardware.

## References

- ETSI EN 300 744, the DVB-T standard
- [gr-dvbt](https://github.com/BogdanDIA/gr-dvbt) by Bogdan Diaconescu
- [gr-dtv documentation](https://wiki.gnuradio.org/index.php/DTV)

## License

GPL-3.0-or-later, the same as GNU Radio. See [LICENSE](LICENSE).
