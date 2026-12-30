# UniFi Protect and third-party ONVIF cameras

Ubiquiti's help article [Third-Party Cameras in UniFi Protect][ui-third] says
that UniFi Protect takes ONVIF cameras from other makers. This page lists
what Protect is reported to take from such a camera, the reported traps and
an order of tests. It is written for a setup with no Ubiquiti AI Port.

The same article says that motion detections, PTZ control and audio are
supported on third-party cameras and that other advanced features are not.
It does not name the ONVIF event topics, the codecs or the ports that
Protect uses. The other claims here come from the sources listed at the end
of the page. Each claim is marked Reported or Unverified, and a reported
claim links its source. This page holds no test results of its own. The
reports differ between Protect releases, so pin a Protect version and retest
after each update.

Several claims come from one project,
[danielwoz/ubiquiti-protect-onvif-event-listener][dw]. It calls its tool
onvif-recorder, and this page calls it the onvif-recorder project.

These notes are not affiliated with Ubiquiti.

## What Protect takes

| Feature | Protect with a third-party ONVIF camera | Mark |
|---|---|---|
| Adoption | Switch on Discover Third-Party Cameras, then adopt the camera from the UniFi Devices page. A camera on another subnet is adopted by IP address through Advanced Adoption | Reported, [Ubiquiti's third-party article][ui-third] |
| Port | The onvif-recorder project added its mock camera by IP address alone, and Protect's log showed the connection on port 80. Whether Protect takes another port is unverified | Reported, the [mock camera page][dw-mock] of [danielwoz/ubiquiti-protect-onvif-event-listener][dw]. Unverified, see the open checks |
| Live view and recording | Yes. Protect shows the camera's highest and lowest quality streams as HQ and LQ. One review of Protect 7.3.70 found choppy video on cameras from two of four makers, and no LQ stream on one maker's cameras | Reported, [Ubiquiti's third-party article][ui-third] and the [Protect 7.3 review][hookup] |
| Motion | Ubiquiti's Protect 7.1 post lists expanded ONVIF support with motion detection. The third-party article says motion detection must be set up on the camera and sent to Protect. Ubiquiti's AI detections article lists motion detection on third-party cameras as needing an AI Port, so the two articles differ. The review of Protect 7.3.70 saw motion events in the timeline for cameras from two of four makers | Reported, the [Protect 7.1 post][ui-71], [Ubiquiti's third-party article][ui-third], [Ubiquiti's AI detections article][ui-ai] and the [Protect 7.3 review][hookup] |
| Person and vehicle tags | Ubiquiti's AI detections article lists person and vehicle detection on third-party cameras as needing an AI Port. The onvif-recorder project says Protect reads only the motion and digital input topics. The review says Protect does not tell smart events from plain motion. Tony's ONVIF RTSP Server says it creates native smart detection events in Protect. Its source says its smart detections depend on the onvif-recorder service running on the console | Reported, [Ubiquiti's AI detections article][ui-ai], the [mock camera page][dw-mock] of [danielwoz/ubiquiti-protect-onvif-event-listener][dw], the [Protect 7.3 review][hookup], the [Tony's ONVIF RTSP Server page][tony] and its [listener source][tony-listener] |
| Pan and tilt | Ubiquiti lists PTZ control as supported. The review of Protect 7.3.70 found working PTZ controls on cameras from three makers | Reported, [Ubiquiti's third-party article][ui-third] and the [Protect 7.3 review][hookup] |
| H.265 | Ubiquiti's third-party article names no codec. One bridge project's page, written for Protect 5.0, says Protect seemed to take H.264 only | Reported, the [onvif-server page][onvif-server]. Unverified on later versions, see the open checks |
| Audio | Ubiquiti's Protect 7.1 post lists expanded ONVIF support with audio. The third-party article says audio on third-party cameras needs transcoding and may use more console resources. Neither names the audio codecs | Reported, the [Protect 7.1 post][ui-71] and [Ubiquiti's third-party article][ui-third] |
| Several cameras behind one host | Two bridge projects give each camera its own MAC address for Protect. One of them says Protect tells cameras apart by MAC address. That page was written for Protect 5.0 | Reported, the [onvif-server page][onvif-server] and the [Tony's ONVIF RTSP Server page][tony]. Unverified on later versions, see the open checks |
| External events | Ubiquiti's API description lists a call that triggers an alarm by webhook. It lists no call that writes a detection, so no supported way to write a class tag was found. The onvif-recorder project writes detections straight into the console's Protect database. It also patches Protect's own files. Tony's ONVIF RTSP Server leans on that same service for its smart detections | Reported, [Ubiquiti's Protect API description][ui-api], version 7.4.120, the [main page][dw-readme] of [danielwoz/ubiquiti-protect-onvif-event-listener][dw] and the [listener source][tony-listener] of Tony's ONVIF RTSP Server |

## Class tags

The onvif-recorder project,
[danielwoz/ubiquiti-protect-onvif-event-listener][dw], patches Protect's own
ONVIF client, and its mock camera is built for Protect 7.3. Its mock camera
page says: "Protect itself only reads the motion and digital-input topics."
That sentence is the project's own, quoted word for word from the
[mock camera page][dw-mock]. The project is under the Apache License 2.0.

If the sentence holds, person and vehicle tags never reach Protect over
ONVIF, whatever the camera or a bridge sends. Reported, the
[mock camera page][dw-mock]. This page has not checked it, see the open
checks.

The two projects named here that put class tags into Protect both do it
through the onvif-recorder service on the console. Reported, the
[main page][dw-readme] of the onvif-recorder project and the
[listener source][tony-listener] of Tony's ONVIF RTSP Server. Ubiquiti's
[API description][ui-api] lists no such call. To stay with what Ubiquiti
documents, show class tags in another tool and use Protect for video and
motion.

## Traps

| Trap | Workaround | Mark |
|---|---|---|
| Protect may expect the camera's ONVIF service on port 80. A bridge may listen on another port | Serve ONVIF on port 80, or redirect port 80 to the bridge's ONVIF port | Unverified, see the open checks |
| A password with a plus sign or a slash may break the video address Protect builds | Keep the password to letters and digits | Unverified, see the open checks |
| A camera clock that is wrong can fail the ONVIF sign-in. The onvif-recorder project reports the cause on some cameras. Each request states when it was made, and the camera compares that with its own clock. Once the clock has drifted, the camera rejects requests although the password is right | Set the camera's date, time and time zone. Keep the clock synced | Reported, [Ubiquiti's third-party article][ui-third] and the [main page][dw-readme] of [danielwoz/ubiquiti-protect-onvif-event-listener][dw] |
| From Protect 7.1, Protect asks the camera for its ONVIF motion events. The requests lack two WS-Addressing headers that one camera maker's cameras require, so those cameras reject them. On 7.1 Protect showed motion detection as available and recorded no motion events. On 7.2 and later it shows motion detection as misconfigured | The onvif-recorder project patches Protect to send the headers, which changes the console. Without the patch, pin a Protect version and retest after each update | Reported. This row restates a passage of the [main page][dw-readme] of [danielwoz/ubiquiti-protect-onvif-event-listener][dw], which is under the Apache License 2.0 |
| A battery camera that sleeps may force Protect to reconnect | None known. Test it | Unverified, see the open checks |
| Some cameras speak neither ONVIF nor RTSP | Such a camera needs a hub, an NVR or a bridge that serves ONVIF. Whether a maker's hub serves ONVIF that Protect adopts is unverified | Reported, the [Neolink page][neolink]. Unverified, see the open checks |

## Test order

Run these against one pinned Protect version, with no AI Port fitted.

1. Read the Protect version. Adopt one camera by IP address, then by
   discovery. Try an ONVIF port other than 80.
2. Log every request Protect sends to the camera.
3. Send motion alone. Then send class events on top and see whether any tag
   appears.
4. Stream H.264, then H.265.
5. Let a battery camera sleep and return. Check that it comes back with no
   re-adoption.
6. Test pan and tilt with a camera that moves.

## Open checks

| Claim | How to check it |
|---|---|
| Protect adopts a camera whose ONVIF service is on a port other than 80 | Serve ONVIF on another port and try to adopt the camera by IP address |
| A password with a plus sign or a slash breaks the video address | Adopt a camera with such a password and watch for video |
| ONVIF motion appears in Protect with no AI Port. Ubiquiti's two help articles differ on this | Send motion from the camera and look at the Protect timeline |
| Protect reads only the motion and digital input topics, so class tags never arrive | Send a class event to Protect and look for a tag |
| Protect records an H.265 stream | Set the camera to H.265 only, adopt it and play back a recording |
| Two cameras behind one address stay separate in Protect | Serve two cameras from one IP and MAC address and adopt both |
| Protect recovers when a battery camera sleeps | Let the camera sleep and return, and check that no re-adoption is needed |
| A maker's hub or NVR serves ONVIF that Protect adopts | Point Protect at the hub's address and try to adopt each camera behind it |
| Pan and tilt moves your camera model from Protect | Adopt the camera and use the PTZ controls |

## Sources

All were read on December 30, 2026.

- Ubiquiti, help article
  [Third-Party Cameras in UniFi Protect][ui-third].
- Ubiquiti, help article
  [UniFi Protect Cameras - AI Detections and Facial Recognition][ui-ai].
- Ubiquiti, blog post [Welcome to Protect 7.1][ui-71], May 13, 2026.
- Ubiquiti, [UniFi Protect API description][ui-api], version 7.4.120.
- The onvif-recorder project,
  [danielwoz/ubiquiti-protect-onvif-event-listener][dw], Apache License 2.0.
  Its [main page][dw-readme] and its [mock camera page][dw-mock] are linked
  at the commit that was read.
- The bridge project [daniela-hase/onvif-server][onvif-server].
- The bridge project
  [BigTonyTones/Tonys-Onvf-RTSP-Server][tony], Tony's ONVIF RTSP Server. Its
  [listener source][tony-listener] is linked at the commit that was read.
- The bridge project [QuantumEntangledAndy/neolink][neolink], Neolink.
- The Hook Up, review
  [UniFi Protect 7.3 + ONVIF Cameras... Is It Finally Time?][hookup],
  October 9, 2026.

[ui-third]: https://help.ui.com/hc/en-us/articles/26301104828439-Third-Party-Cameras-in-UniFi-Protect
[ui-ai]: https://help.ui.com/hc/en-us/articles/360058867233-UniFi-Protect-Cameras-AI-Detections-and-Facial-Recognition
[ui-71]: https://blog.ui.com/article/welcome-to-protect-7-1
[ui-api]: https://developer.ui.com/protect/v7.4.120/gettingstarted
[dw]: https://github.com/danielwoz/ubiquiti-protect-onvif-event-listener
[dw-readme]: https://github.com/danielwoz/ubiquiti-protect-onvif-event-listener/blob/3ae3704e45d3f4cbc3fc6ce46da200f664aa7f39/README.md
[dw-mock]: https://github.com/danielwoz/ubiquiti-protect-onvif-event-listener/blob/3ae3704e45d3f4cbc3fc6ce46da200f664aa7f39/tools/mock-camera/README.md
[onvif-server]: https://github.com/daniela-hase/onvif-server
[tony]: https://github.com/BigTonyTones/Tonys-Onvf-RTSP-Server
[tony-listener]: https://github.com/BigTonyTones/Tonys-Onvf-RTSP-Server/blob/0c1527c0fe8bccd9b701b49a0b56717294999ea8/app/protect_listener.py
[neolink]: https://github.com/QuantumEntangledAndy/neolink
[hookup]: https://www.thesmarthomehookup.com/test_install/unifi-protect-7-3-onvif-cameras-is-it-finally-time/
