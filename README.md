# wfd

The source side of a Wi-Fi Display (Miracast) session for Foundation programs: the RTSP
exchange that settles the video stream with a receiver. Wi-Fi Direct, sockets and the media
stay with the caller; this package reads and writes bytes.

## Session

The receiver connects to the source on TCP `ControlPort()`, 7236.
`NewSource(host, width, height, serverPort, session)` takes the source's address on the link,
the size of the picture it sends, the UDP port the stream leaves from and the session
identifier.

- `Start()` writes the first `OPTIONS` request.
- `Take(data)` takes what the receiver sent and returns what to write back: the answers to its
  requests and the next step of the exchange. It asks for `wfd_video_formats` and
  `wfd_client_rtp_ports`, sets the format with `SET_PARAMETER`, then triggers `SETUP`. It fails
  when the receiver answers a step with anything but 200, or takes no video.
- `Playing()` is true from the receiver's `PLAY` to its `PAUSE` or `TEARDOWN`;
  `ReceiverPort()` is where the stream goes and `Chosen()` what it carries.
- `TakeKeyRequest()` is true once when play starts and after each `wfd_idr_request`.
- `KeepAlive()` writes a `GET_PARAMETER` to send while the session lives, every few seconds
  less than `SessionTimeout()`. `Teardown()` asks the receiver to end the session, which it does
  with a `TEARDOWN` of its own; `Ended()` then turns true.

The stream itself is an MPEG transport stream in RTP, payload type 33, seven transport packets
to a datagram, as `rtp`'s `Packetizer.Transport` writes it.

## Formats

`Choose(formats, width, height)` reads a receiver's `wfd_video_formats` and settles on one
mode: Constrained High when the receiver decodes it, then the mode of the picture's size, else
the largest of the same shape that fits, else the largest that fits, else the smallest. Rates
of 30 frames a second come before 60, interlaced modes are never chosen, and the H.264 level
of the mode must be one the receiver reaches. `Choice.Format()` writes the value the source
sets in return.

`Next(data)` reads one RTSP message, and `Parameter(body, name)` and `Names(body, name)` read
a `text/parameters` body.

## Use

```
dependency wfd ^0.1.0 registry foundation
```

## License

MIT OR Apache-2.0.
