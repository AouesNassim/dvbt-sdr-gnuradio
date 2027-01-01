# DVB-T transmitter and receiver in GNU Radio

A software DVB-T chain that takes an MPEG-2 video file, turns it into an 8K-mode OFDM signal, and decodes it back to video.

Lab mini-project for the *SDR-based Design for RadioCom* course at USTHB, by **Nassim Aoues** and **Yanis Bouazzi**.

![Received 16-QAM constellation](images/constellation-16qam.png)
*16-QAM constellation received through the USRP: 16 clear clusters.*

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

**Combined version:** both chains in one flowgraph, sending and receiving through a USRP B210. Greyed-out blocks are disabled.

![Combined flowgraph with USRP blocks](images/combined-usrp.png)

## Tests

1. **File loopback:** the receiver reads the I/Q file written by the transmitter. There is no noise or multipath, so any error comes from the chain itself.
2. **Radio hardware:** the combined flowgraph with a USRP B210, one antenna on TX/RX and one on RX2, with gain controls for each side.

We checked the output for MPEG sync bytes every 188 bytes, then played the recovered video.

**What we would improve:**

- The computer sometimes could not keep up with the USRP: the log shows occasional overflows and underflows, which means lost samples.
- We did not measure bit error rate against signal-to-noise ratio.

## Run it

You need GNU Radio 3.10 with `gr-dtv`, and FFmpeg to prepare a video. The USRP version also needs UHD and a USRP.

1. Create the input video in the `flowgraphs` folder:
   ```bash
   ffmpeg -i video.mp4 -c:v mpeg2video -b:v 3M -c:a mp2 -b:a 192k -muxrate 5000000 input.ts
   ```
2. Open `dvbt_tx_8k.grc` in GNU Radio Companion and run it from that folder. The video loops, so stop it after a few seconds: the I/Q file grows quickly.
3. Run `dvbt_rx_8k.grc`, then play `reception_output.ts`.

For the USRP version, run `DVBT_Tx_Rx.grc` instead. **It transmits a radio signal**, so check your local rules first, or connect TX to RX with a cable and a suitable attenuator.

`output_received.ts` holds I/Q samples, not video.

## About the flowgraphs

| File | Purpose |
|---|---|
| `dvbt_tx_8k.grc` | Transmitter, writes an I/Q file |
| `dvbt_rx_8k.grc` | Receiver, reads that file |
| `DVBT_Tx_Rx.grc` | Both together, through a USRP B210 |

These are our project files with two changes: file paths are now relative, and the USRP frequency in `DVBT_Tx_Rx.grc` is corrected. In our original file, both USRP blocks were left at 0 instead of using the 2.48 GHz setting, so our hardware test did not run at the planned frequency. The corrected version has not been tested on hardware yet.

They are based on the `dvbt_tx_8k.grc` and `dvbt_rx_8k.grc` examples in [GNU Radio's gr-dtv](https://github.com/gnuradio/gnuradio/tree/maint-3.10/gr-dtv/examples). We changed the constellation, bandwidth and frequency, added the file loopback, and combined both chains for the USRP.

## References

- ETSI EN 300 744, the DVB-T standard
- [gr-dvbt](https://github.com/BogdanDIA/gr-dvbt) by Bogdan Diaconescu
- [gr-dtv documentation](https://wiki.gnuradio.org/index.php/DTV)

## License

GPL-3.0-or-later, the same as GNU Radio. See [LICENSE](LICENSE).
