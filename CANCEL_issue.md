# CANCEL issue

Related to #385.

Confirmed that CANCEL does not work once the INVITE has been rejected with 407 (so a second INVITE with credentials is generated). If 100/180 is received and `session.terminate()` is called, CANCEL is not sent.

This is a full log in Tryit-JsSIP which perfectly reproduces the bug:

```
2016-06-28 17:39:21.356 jssip.js:22521 JsSIP:UA call() +8s
2016-06-28 17:39:21.356 jssip.js:22521 JsSIP:RTCSession new +0ms
2016-06-28 17:39:21.358 jssip.js:22521 JsSIP:RTCSession connect() +2ms
2016-06-28 17:39:21.360 jssip.js:22521 rtcninja:RTCPeerConnection new | [pcConfig:Object, pcConstraints:null] +2ms
2016-06-28 17:39:21.361 jssip.js:22521 rtcninja:RTCPeerConnection setConfigurationAndOptions | processed pcConfig: Object +0ms
2016-06-28 17:39:21.363 jssip.js:22521 JsSIP:RTCSession newRTCSession +3ms
2016-06-28 17:39:21.363 gui.js:74 Tryit: getSession
2016-06-28 17:39:21.364 gui.js:24 Tryit: createSession
2016-06-28 17:39:21.364 gui.js:74 Tryit: getSession
2016-06-28 17:39:21.364 gui.js:99 Tryit: createCompositionIndicator
2016-06-28 17:39:21.365 iscomposing.js:1146 iscomposing:CompositionIndicator new() | [options:Object] +39s
2016-06-28 17:39:21.365 iscomposing.js:1146 iscomposing:Composer new() | processed options [format:0, refreshInterval:120, idleTimeout:15] +0ms
2016-06-28 17:39:21.366 iscomposing.js:1146 iscomposing:Receiver new() | processed options [format:0] +1ms
2016-06-28 17:39:21.367 iscomposing.js:1146 iscomposing:CompositionIndicator idle() +1ms
2016-06-28 17:39:21.367 iscomposing.js:1146 iscomposing:Composer setStatus() | from IDLE to IDLE +0ms
2016-06-28 17:39:21.368 gui.js:90 Tryit: renderSessions
2016-06-28 17:39:21.382 jssip.js:22521 rtcninja:Adapter getUserMedia() | constraints: Object +19ms
2016-06-28 17:39:21.390 jssip.js:22521 rtcninja:Adapter getUserMedia() | success +7ms
2016-06-28 17:39:21.390 jssip.js:22521 rtcninja:RTCPeerConnection addStream() | stream: MediaStream +1ms
2016-06-28 17:39:21.400 jssip.js:22521 JsSIP:RTCSession session connecting +10ms
2016-06-28 17:39:21.400 jssip.js:22521 rtcninja:RTCPeerConnection getLocalStreams() +0ms
2016-06-28 17:39:21.401 jssip.js:22521 rtcninja:RTCPeerConnection getLocalStreams() +1ms
2016-06-28 17:39:21.402 jssip.js:22521 JsSIP:RTCSession createLocalDescription() +1ms
2016-06-28 17:39:21.402 jssip.js:22521 rtcninja:RTCPeerConnection createOffer() +0ms
2016-06-28 17:39:21.404 jssip.js:22521 rtcninja:RTCPeerConnection createOffer() | success +2ms
2016-06-28 17:39:21.405 jssip.js:22521 rtcninja:RTCPeerConnection setLocalDescription() +1ms
2016-06-28 17:39:21.407 jssip.js:22521 rtcninja:RTCPeerConnection onnegotiationneeded() +2ms
2016-06-28 17:39:21.408 jssip.js:22521 rtcninja:RTCPeerConnection onsignalingstatechange() | signalingState: have-local-offer +0ms
2016-06-28 17:39:21.408 jssip.js:22521 rtcninja:RTCPeerConnection setLocalDescription() | success +1ms
2016-06-28 17:39:21.409 jssip.js:22521 rtcninja:RTCPeerConnection setLocalDescription() | ending gathering in 2000 ms (gatheringTimeout option) +1ms
2016-06-28 17:39:21.409 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m0(audio) candidate:1005203864 1 udp 2122260223 192.168.1.40 63482 typ host generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +0ms
2016-06-28 17:39:21.410 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m0(audio) candidate:1005203864 2 udp 2122260222 192.168.1.40 54956 typ host generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +1ms
2016-06-28 17:39:21.410 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m1(video) candidate:1005203864 1 udp 2122260223 192.168.1.40 63570 typ host generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +0ms
2016-06-28 17:39:21.410 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m1(video) candidate:1005203864 2 udp 2122260222 192.168.1.40 63124 typ host generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +0ms
2016-06-28 17:39:21.436 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m1(video) candidate:3455731788 1 udp 1686052607 1.2.3.4 63570 typ srflx raddr 192.168.1.40 rport 63570 generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +26ms
2016-06-28 17:39:21.437 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m0(audio) candidate:3455731788 1 udp 1686052607 1.2.3.4 63482 typ srflx raddr 192.168.1.40 rport 63482 generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +1ms
2016-06-28 17:39:21.438 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m0(audio) candidate:3455731788 2 udp 1686052606 1.2.3.4 54956 typ srflx raddr 192.168.1.40 rport 54956 generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +1ms
2016-06-28 17:39:21.438 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m1(video) candidate:3455731788 2 udp 1686052606 1.2.3.4 63124 typ srflx raddr 192.168.1.40 rport 63124 generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +0ms
2016-06-28 17:39:21.510 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m0(audio) candidate:1969868136 1 tcp 1518280447 192.168.1.40 9 typ host tcptype active generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +72ms
2016-06-28 17:39:21.510 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m0(audio) candidate:1969868136 2 tcp 1518280446 192.168.1.40 9 typ host tcptype active generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +0ms
2016-06-28 17:39:21.511 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m1(video) candidate:1969868136 1 tcp 1518280447 192.168.1.40 9 typ host tcptype active generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +1ms
2016-06-28 17:39:21.511 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | m1(video) candidate:1969868136 2 tcp 1518280446 192.168.1.40 9 typ host tcptype active generation 0 ufrag 6M/oxDJOhWtsyySQ network-id 1 +0ms
2016-06-28 17:39:21.569 jssip.js:22521 rtcninja:RTCPeerConnection onicecandidate() | end of candidates +58ms
2016-06-28 17:39:21.571 jssip.js:22521 JsSIP:Transport send() +2ms
2016-06-28 17:39:21.571 jssip.js:22521 JsSIP:Transport sending message:

INVITE sip:1111@SOMESERVER.COM SIP/2.0
Via: SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK5031575
Max-Forwards: 69
To: <sip:1111@SOMESERVER.COM>
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1739 INVITE
X-Can-Renegotiate: true
Contact: <sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob>
Content-Type: application/sdp
Session-Expires: 90
Allow: INVITE,ACK,CANCEL,BYE,UPDATE,MESSAGE,OPTIONS,REFER,INFO
Supported: timer,ice,replaces,outbound
User-Agent: JsSIP 2.0.2
Content-Length: 4116

v=0
o=- 1838728652372874781 2 IN IP4 127.0.0.1
s=-
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
m=audio 63482 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 1.2.3.4
a=rtcp:54956 IN IP4 1.2.3.4
a=candidate:1005203864 1 udp 2122260223 192.168.1.40 63482 typ host generation 0 network-id 1
a=candidate:1005203864 2 udp 2122260222 192.168.1.40 54956 typ host generation 0 network-id 1
a=candidate:3455731788 1 udp 1686052607 1.2.3.4 63482 typ srflx raddr 192.168.1.40 rport 63482 generation 0 network-id 1
a=candidate:3455731788 2 udp 1686052606 1.2.3.4 54956 typ srflx raddr 192.168.1.40 rport 54956 generation 0 network-id 1
a=candidate:1969868136 1 tcp 1518280447 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=candidate:1969868136 2 tcp 1518280446 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=ice-ufrag:6M/oxDJOhWtsyySQ
a=ice-pwd:8LHvG1KCYH0mBkpy2/I/8yu3
a=fingerprint:sha-256 B3:8C:4D:57:65:45:4D:D7:FC:43:F7:1E:4B:C2:75:2A:03:CB:BA:53:E1:FA:26:FB:BB:71:B3:3D:2C:24:C4:FF
a=setup:actpass
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=sendrecv
a=rtcp-mux
a=rtpmap:111 opus/48000/2
a=rtcp-fb:111 transport-cc
a=fmtp:111 minptime=10;useinbandfec=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=maxptime:60
a=ssrc:195419465 cname:p6deyn45r8c6K+ZM
a=ssrc:195419465 msid:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn b261831f-51cb-42ab-aa1a-779694ed1112
a=ssrc:195419465 mslabel:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
a=ssrc:195419465 label:b261831f-51cb-42ab-aa1a-779694ed1112
m=video 63570 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 1.2.3.4
a=rtcp:63124 IN IP4 1.2.3.4
a=candidate:1005203864 1 udp 2122260223 192.168.1.40 63570 typ host generation 0 network-id 1
a=candidate:1005203864 2 udp 2122260222 192.168.1.40 63124 typ host generation 0 network-id 1
a=candidate:3455731788 1 udp 1686052607 1.2.3.4 63570 typ srflx raddr 192.168.1.40 rport 63570 generation 0 network-id 1
a=candidate:3455731788 2 udp 1686052606 1.2.3.4 63124 typ srflx raddr 192.168.1.40 rport 63124 generation 0 network-id 1
a=candidate:1969868136 1 tcp 1518280447 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=candidate:1969868136 2 tcp 1518280446 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=ice-ufrag:6M/oxDJOhWtsyySQ
a=ice-pwd:8LHvG1KCYH0mBkpy2/I/8yu3
a=fingerprint:sha-256 B3:8C:4D:57:65:45:4D:D7:FC:43:F7:1E:4B:C2:75:2A:03:CB:BA:53:E1:FA:26:FB:BB:71:B3:3D:2C:24:C4:FF
a=setup:actpass
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=sendrecv
a=rtcp-mux
a=rtcp-rsize
a=rtpmap:100 VP8/90000
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtpmap:101 VP9/90000
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=ssrc-group:FID 1678361443 1437931840
a=ssrc:1678361443 cname:p6deyn45r8c6K+ZM
a=ssrc:1678361443 msid:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn ee796e39-873b-427e-b801-dfcfe66ea49c
a=ssrc:1678361443 mslabel:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
a=ssrc:1678361443 label:ee796e39-873b-427e-b801-dfcfe66ea49c
a=ssrc:1437931840 cname:p6deyn45r8c6K+ZM
a=ssrc:1437931840 msid:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn ee796e39-873b-427e-b801-dfcfe66ea49c
a=ssrc:1437931840 mslabel:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
a=ssrc:1437931840 label:ee796e39-873b-427e-b801-dfcfe66ea49c

 +0ms
2016-06-28 17:39:21.572 jssip.js:22521 JsSIP:WebSocketInterface send() +1ms
2016-06-28 17:39:21.696 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +124ms
2016-06-28 17:39:21.697 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 100 Trying
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK5031575;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
To: <sip:1111@SOMESERVER.COM>
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1739 INVITE
User-Agent:SOME_USER_AGENT
l:0


 +1ms
2016-06-28 17:39:21.700 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:21.700 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +0ms
2016-06-28 17:39:21.701 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 407 Proxy Authentication Required
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK5031575;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=0g1g5B4c3D01g
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1739 INVITE
User-Agent:SOME_USER_AGENT
Accept:application/sdp
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
Proxy-Authenticate:Digest realm="SOMESERVER.COM",nonce="c883d1c7-443e-4f7b-be80-2ba5013c44f6",algorithm=MD5,qop="auth"
l:0


 +0ms
2016-06-28 17:39:21.703 jssip.js:22521 JsSIP:Transport send() +3ms
2016-06-28 17:39:21.703 jssip.js:22521 JsSIP:Transport sending message:

ACK sip:1111@SOMESERVER.COM SIP/2.0
Via: SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK5031575
To: <sip:1111@SOMESERVER.COM>;tag=0g1g5B4c3D01g
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1739 ACK
Content-Length: 0


 +0ms
2016-06-28 17:39:21.704 jssip.js:22521 JsSIP:WebSocketInterface send() +0ms
2016-06-28 17:39:21.704 jssip.js:22521 JsSIP:DigestAuthentication authenticate() | response generated +1ms
2016-06-28 17:39:21.705 jssip.js:22521 JsSIP:Transport send() +1ms
2016-06-28 17:39:21.706 jssip.js:22521 JsSIP:Transport sending message:

INVITE sip:1111@SOMESERVER.COM SIP/2.0
Via: SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234
Max-Forwards: 69
To: <sip:1111@SOMESERVER.COM>
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
Proxy-Authorization: Digest algorithm=MD5, username="3333", realm="SOMESERVER.COM", nonce="c883d1c7-443e-4f7b-be80-2ba5013c44f6", uri="sip:1111@SOMESERVER.COM", response="1d8a72644641a979ce08b06ed07e90cc", qop=auth, cnonce="ot3lqel7recl", nc=00000001
X-Can-Renegotiate: true
Contact: <sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob>
Content-Type: application/sdp
Session-Expires: 90
Allow: INVITE,ACK,CANCEL,BYE,UPDATE,MESSAGE,OPTIONS,REFER,INFO
Supported: timer,ice,replaces,outbound
User-Agent: JsSIP 2.0.2
Content-Length: 4116

v=0
o=- 1838728652372874781 2 IN IP4 127.0.0.1
s=-
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
m=audio 63482 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 1.2.3.4
a=rtcp:54956 IN IP4 1.2.3.4
a=candidate:1005203864 1 udp 2122260223 192.168.1.40 63482 typ host generation 0 network-id 1
a=candidate:1005203864 2 udp 2122260222 192.168.1.40 54956 typ host generation 0 network-id 1
a=candidate:3455731788 1 udp 1686052607 1.2.3.4 63482 typ srflx raddr 192.168.1.40 rport 63482 generation 0 network-id 1
a=candidate:3455731788 2 udp 1686052606 1.2.3.4 54956 typ srflx raddr 192.168.1.40 rport 54956 generation 0 network-id 1
a=candidate:1969868136 1 tcp 1518280447 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=candidate:1969868136 2 tcp 1518280446 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=ice-ufrag:6M/oxDJOhWtsyySQ
a=ice-pwd:8LHvG1KCYH0mBkpy2/I/8yu3
a=fingerprint:sha-256 B3:8C:4D:57:65:45:4D:D7:FC:43:F7:1E:4B:C2:75:2A:03:CB:BA:53:E1:FA:26:FB:BB:71:B3:3D:2C:24:C4:FF
a=setup:actpass
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=sendrecv
a=rtcp-mux
a=rtpmap:111 opus/48000/2
a=rtcp-fb:111 transport-cc
a=fmtp:111 minptime=10;useinbandfec=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=maxptime:60
a=ssrc:195419465 cname:p6deyn45r8c6K+ZM
a=ssrc:195419465 msid:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn b261831f-51cb-42ab-aa1a-779694ed1112
a=ssrc:195419465 mslabel:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
a=ssrc:195419465 label:b261831f-51cb-42ab-aa1a-779694ed1112
m=video 63570 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 1.2.3.4
a=rtcp:63124 IN IP4 1.2.3.4
a=candidate:1005203864 1 udp 2122260223 192.168.1.40 63570 typ host generation 0 network-id 1
a=candidate:1005203864 2 udp 2122260222 192.168.1.40 63124 typ host generation 0 network-id 1
a=candidate:3455731788 1 udp 1686052607 1.2.3.4 63570 typ srflx raddr 192.168.1.40 rport 63570 generation 0 network-id 1
a=candidate:3455731788 2 udp 1686052606 1.2.3.4 63124 typ srflx raddr 192.168.1.40 rport 63124 generation 0 network-id 1
a=candidate:1969868136 1 tcp 1518280447 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=candidate:1969868136 2 tcp 1518280446 192.168.1.40 9 typ host tcptype active generation 0 network-id 1
a=ice-ufrag:6M/oxDJOhWtsyySQ
a=ice-pwd:8LHvG1KCYH0mBkpy2/I/8yu3
a=fingerprint:sha-256 B3:8C:4D:57:65:45:4D:D7:FC:43:F7:1E:4B:C2:75:2A:03:CB:BA:53:E1:FA:26:FB:BB:71:B3:3D:2C:24:C4:FF
a=setup:actpass
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=sendrecv
a=rtcp-mux
a=rtcp-rsize
a=rtpmap:100 VP8/90000
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtpmap:101 VP9/90000
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=ssrc-group:FID 1678361443 1437931840
a=ssrc:1678361443 cname:p6deyn45r8c6K+ZM
a=ssrc:1678361443 msid:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn ee796e39-873b-427e-b801-dfcfe66ea49c
a=ssrc:1678361443 mslabel:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
a=ssrc:1678361443 label:ee796e39-873b-427e-b801-dfcfe66ea49c
a=ssrc:1437931840 cname:p6deyn45r8c6K+ZM
a=ssrc:1437931840 msid:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn ee796e39-873b-427e-b801-dfcfe66ea49c
a=ssrc:1437931840 mslabel:Ukx43UfJp2XWb9I8og6khd7ClF7qJIDrNoVn
a=ssrc:1437931840 label:ee796e39-873b-427e-b801-dfcfe66ea49c

 +1ms
2016-06-28 17:39:21.706 jssip.js:22521 JsSIP:WebSocketInterface send() +0ms
2016-06-28 17:39:21.707 jssip.js:22521 JsSIP:InviteClientTransaction Timer D expired for transaction z9hG4bK5031575 +1ms
2016-06-28 17:39:21.853 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +146ms
2016-06-28 17:39:21.854 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 100 Trying
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
To: <sip:1111@SOMESERVER.COM>
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
User-Agent:SOME_USER_AGENT
l:0


 +1ms
2016-06-28 17:39:21.857 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:22.569 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +712ms
2016-06-28 17:39:22.570 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 180 Ringing
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Accept:application/sdp
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
l:0
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no


 +1ms
2016-06-28 17:39:22.596 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +25ms
2016-06-28 17:39:22.596 jssip.js:22521 JsSIP:Dialog new UAC dialog created with status EARLY +1ms
2016-06-28 17:39:22.597 jssip.js:22521 JsSIP:RTCSession session progress +1ms
2016-06-28 17:39:25.099 gui.js:536 Tryit: chatInputBlur
2016-06-28 17:39:25.100 gui.js:74 Tryit: getSession
2016-06-28 17:39:25.100 iscomposing.js:1146 iscomposing:CompositionIndicator idle() +4s
2016-06-28 17:39:25.101 iscomposing.js:1146 iscomposing:Composer setStatus() | from IDLE to IDLE +1ms
2016-06-28 17:39:25.111 gui.js:499 Tryit: buttonHangupClick
2016-06-28 17:39:25.112 jssip.js:22521 JsSIP:RTCSession terminate() +3s
2016-06-28 17:39:25.113 jssip.js:22521 JsSIP:RTCSession canceling session +1ms
2016-06-28 17:39:25.114 jssip.js:22521 JsSIP:RTCSession session failed +1ms
2016-06-28 17:39:25.115 jssip.js:22521 JsSIP:RTCSession close() +1ms
2016-06-28 17:39:25.116 jssip.js:22521 rtcninja:RTCPeerConnection close() +0ms
2016-06-28 17:39:25.122 jssip.js:22521 JsSIP:RTCSession close() | closing local MediaStream +7ms
2016-06-28 17:39:25.123 jssip.js:22521 rtcninja:Adapter closeMediaStream() | calling stop() on all the MediaStreamTrack +1ms
2016-06-28 17:39:25.124 jssip.js:22521 JsSIP:Dialog dialog 1ebov25kuu0jgdj5ibg218r16jec161St966mg0ppmc deleted +1ms
2016-06-28 17:39:25.125 gui.js:53 Tryit: removeSession
2016-06-28 17:39:25.126 iscomposing.js:1146 iscomposing:CompositionIndicator close() +25ms
2016-06-28 17:39:25.127 iscomposing.js:1146 iscomposing:Composer setStatus() | from IDLE to IDLE +1ms
2016-06-28 17:39:25.129 iscomposing.js:1146 iscomposing:Receiver setStatus() | from IDLE to IDLE +2ms
2016-06-28 17:39:25.130 gui.js:90 Tryit: renderSessions
2016-06-28 17:39:25.131 gui.js:551 Tryit: sessionClick()
2016-06-28 17:39:25.131 gui.js:558 Setting lastSelectedCall
2016-06-28 17:39:25.132 jssip.js:22521 rtcninja:RTCPeerConnection getRemoteStreams() +8ms
2016-06-28 17:39:25.134 jssip.js:22521 rtcninja:RTCPeerConnection oniceconnectionstatechange() | iceConnectionState: closed +2ms
2016-06-28 17:39:25.135 jssip.js:22521 rtcninja:RTCPeerConnection onsignalingstatechange() | signalingState: closed +0ms
2016-06-28 17:39:30.757 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +6s
2016-06-28 17:39:30.758 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +0ms
2016-06-28 17:39:30.760 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:30.761 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +1ms
2016-06-28 17:39:30.761 jssip.js:22521 JsSIP:Transport received text message:

INFO sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob SIP/2.0
v:SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKpa9KyX1HNH2mg
Max-Forwards:70
f:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
t:"qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
i:1ebov25kuu0jgdj5ibg2
CSeq:93228141 INFO
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
c:application/media_control+xml
l:149

<?xml version="1.0" encoding="utf-8" ?>
<media_control><vc_primitive><to_encoder><picture_fast_update /></to_encoder></vc_primitive></media_control>

 +0ms
2016-06-28 17:39:30.767 jssip.js:22521 JsSIP:Transport send() +6ms
2016-06-28 17:39:30.767 jssip.js:22521 JsSIP:Transport sending message:

SIP/2.0 481 Call/Transaction Does Not Exist
Via: SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKpa9KyX1HNH2mg
To: "qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
From: <sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 93228141 INFO
Supported: outbound
Content-Length: 0


 +0ms
2016-06-28 17:39:30.767 jssip.js:22521 JsSIP:WebSocketInterface send() +0ms
2016-06-28 17:39:30.769 jssip.js:22521 JsSIP:NonInviteServerTransaction Timer J expired for transaction z9hG4bKpa9KyX1HNH2mg +2ms
2016-06-28 17:39:30.962 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +193ms
2016-06-28 17:39:30.963 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +1ms
2016-06-28 17:39:30.968 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +4ms
2016-06-28 17:39:31.989 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +1s
2016-06-28 17:39:31.990 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +1ms
2016-06-28 17:39:31.993 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:34.032 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +2s
2016-06-28 17:39:34.033 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +1ms
2016-06-28 17:39:34.036 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:35.567 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +2s
2016-06-28 17:39:35.568 jssip.js:22521 JsSIP:Transport received text message:

INFO sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob SIP/2.0
v:SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKQK2c0rjNjtr7B
Max-Forwards:70
f:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
t:"qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
i:1ebov25kuu0jgdj5ibg2
CSeq:93228142 INFO
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
c:application/media_control+xml
l:149

<?xml version="1.0" encoding="utf-8" ?>
<media_control><vc_primitive><to_encoder><picture_fast_update /></to_encoder></vc_primitive></media_control>

 +1ms
2016-06-28 17:39:35.570 jssip.js:22521 JsSIP:Transport send() +2ms
2016-06-28 17:39:35.571 jssip.js:22521 JsSIP:Transport sending message:

SIP/2.0 481 Call/Transaction Does Not Exist
Via: SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKQK2c0rjNjtr7B
To: "qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
From: <sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 93228142 INFO
Supported: outbound
Content-Length: 0


 +1ms
2016-06-28 17:39:35.571 jssip.js:22521 JsSIP:WebSocketInterface send() +0ms
2016-06-28 17:39:35.572 jssip.js:22521 JsSIP:NonInviteServerTransaction Timer J expired for transaction z9hG4bKQK2c0rjNjtr7B +1ms
2016-06-28 17:39:38.024 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +2s
2016-06-28 17:39:38.024 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +0ms
2016-06-28 17:39:38.027 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:40.583 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +3s
2016-06-28 17:39:40.583 jssip.js:22521 JsSIP:Transport received text message:

INFO sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob SIP/2.0
v:SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKrvU51K3rF3etQ
Max-Forwards:70
f:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
t:"qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
i:1ebov25kuu0jgdj5ibg2
CSeq:93228143 INFO
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
c:application/media_control+xml
l:149

<?xml version="1.0" encoding="utf-8" ?>
<media_control><vc_primitive><to_encoder><picture_fast_update /></to_encoder></vc_primitive></media_control>

 +0ms
2016-06-28 17:39:40.586 jssip.js:22521 JsSIP:Transport send() +3ms
2016-06-28 17:39:40.586 jssip.js:22521 JsSIP:Transport sending message:

SIP/2.0 481 Call/Transaction Does Not Exist
Via: SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKrvU51K3rF3etQ
To: "qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
From: <sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 93228143 INFO
Supported: outbound
Content-Length: 0


 +0ms
2016-06-28 17:39:40.587 jssip.js:22521 JsSIP:WebSocketInterface send() +1ms
2016-06-28 17:39:40.587 jssip.js:22521 JsSIP:NonInviteServerTransaction Timer J expired for transaction z9hG4bKrvU51K3rF3etQ +0ms
2016-06-28 17:39:42.015 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +1s
2016-06-28 17:39:42.016 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +1ms
2016-06-28 17:39:42.019 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:42.213 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +194ms
2016-06-28 17:39:42.213 jssip.js:22521 JsSIP:Transport received text message:

INFO sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob SIP/2.0
v:SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKS5my3emvcc5cK
Max-Forwards:70
f:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
t:"qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
i:1ebov25kuu0jgdj5ibg2
CSeq:93228144 INFO
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
c:application/media_control+xml
l:149

<?xml version="1.0" encoding="utf-8" ?>
<media_control><vc_primitive><to_encoder><picture_fast_update /></to_encoder></vc_primitive></media_control>

 +0ms
2016-06-28 17:39:42.216 jssip.js:22521 JsSIP:Transport send() +3ms
2016-06-28 17:39:42.216 jssip.js:22521 JsSIP:Transport sending message:

SIP/2.0 481 Call/Transaction Does Not Exist
Via: SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKS5my3emvcc5cK
To: "qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
From: <sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 93228144 INFO
Supported: outbound
Content-Length: 0


 +0ms
2016-06-28 17:39:42.217 jssip.js:22521 JsSIP:WebSocketInterface send() +1ms
2016-06-28 17:39:42.217 jssip.js:22521 JsSIP:NonInviteServerTransaction Timer J expired for transaction z9hG4bKS5my3emvcc5cK +0ms
2016-06-28 17:39:45.494 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +3s
2016-06-28 17:39:45.494 jssip.js:22521 JsSIP:Transport received text message:

INFO sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob SIP/2.0
v:SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKteeQ594Z9mUZe
Max-Forwards:70
f:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
t:"qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
i:1ebov25kuu0jgdj5ibg2
CSeq:93228145 INFO
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
c:application/media_control+xml
l:149

<?xml version="1.0" encoding="utf-8" ?>
<media_control><vc_primitive><to_encoder><picture_fast_update /></to_encoder></vc_primitive></media_control>

 +0ms
2016-06-28 17:39:45.498 jssip.js:22521 JsSIP:Transport send() +4ms
2016-06-28 17:39:45.499 jssip.js:22521 JsSIP:Transport sending message:

SIP/2.0 481 Call/Transaction Does Not Exist
Via: SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKteeQ594Z9mUZe
To: "qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
From: <sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 93228145 INFO
Supported: outbound
Content-Length: 0


 +1ms
2016-06-28 17:39:45.499 jssip.js:22521 JsSIP:WebSocketInterface send() +0ms
2016-06-28 17:39:45.500 jssip.js:22521 JsSIP:NonInviteServerTransaction Timer J expired for transaction z9hG4bKteeQ594Z9mUZe +1ms
2016-06-28 17:39:45.597 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +96ms
2016-06-28 17:39:45.597 jssip.js:22521 JsSIP:Transport received text message:

BYE sip:om90pbqc@cld2r7j4p2ar.invalid;transport=ws;ob SIP/2.0
v:SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKUQ7F74N36XHja
Max-Forwards:70
f:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
t:"qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
i:1ebov25kuu0jgdj5ibg2
CSeq:93228146 BYE
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
Reason:SIP;cause=200;text="RTP Timeout"
l:0


 +1ms
2016-06-28 17:39:45.600 jssip.js:22521 JsSIP:Transport send() +3ms
2016-06-28 17:39:45.600 jssip.js:22521 JsSIP:Transport sending message:

SIP/2.0 481 Call/Transaction Does Not Exist
Via: SIP/2.0/WSS 4.5.6.7:8443;branch=z9hG4bKUQ7F74N36XHja
To: "qweqwe"<sip:3333@SOMESERVER.COM>;tag=18r16jec16
From: <sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 93228146 BYE
Supported: outbound
Content-Length: 0


 +0ms
2016-06-28 17:39:45.601 jssip.js:22521 JsSIP:WebSocketInterface send() +0ms
2016-06-28 17:39:45.601 jssip.js:22521 JsSIP:NonInviteServerTransaction Timer J expired for transaction z9hG4bKUQ7F74N36XHja +1ms
2016-06-28 17:39:46.007 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +406ms
2016-06-28 17:39:46.008 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +1ms
2016-06-28 17:39:46.013 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +4ms
2016-06-28 17:39:50.263 jssip.js:22521 JsSIP:WebSocketInterface received WebSocket message +4s
2016-06-28 17:39:50.263 jssip.js:22521 JsSIP:Transport received text message:

SIP/2.0 200 OK
v:SIP/2.0/WSS cld2r7j4p2ar.invalid;branch=z9hG4bK7958234;received=4.5.6.7;rport=57486
From: "qweqwe" <sip:3333@SOMESERVER.COM>;tag=18r16jec16
t:<sip:1111@SOMESERVER.COM>;tag=1St966mg0ppmc
Call-ID: 1ebov25kuu0jgdj5ibg2
CSeq: 1740 INVITE
m:<sip:1111@4.5.6.7:5060;transport=udp>
User-Agent:SOME_USER_AGENT
Allow:INVITE,ACK,BYE,CANCEL,OPTIONS,MESSAGE,INFO,UPDATE,REGISTER,REFER,NOTIFY,PUBLISH,SUBSCRIBE
k:path,replaces
u:talk,hold,conference,presence,as-feature-event,dialog,line-seize,call-info,sla,include-session-description,presence.winfo,message-summary,refer
c:application/sdp
Content-Disposition:session
l:2966
Remote-Party-ID:"Outbound Call"<sip:5tbp5euj@SOMESERVER.COM>;party=calling;privacy=off;screen=no

v=0
o=FreeSWITCH 3493640056 3493640057 IN IP4 4.5.6.7
s=FreeSWITCH
t=0 0
a=group:BUNDLE audio video
a=msid-semantic: WMS ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
m=audio 30752 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 126
c=IN IP4 4.5.6.7
a=rtpmap:111 opus/48000/2
a=fmtp:111 minptime=10; useinbandfec=1; cbr=0; usedtx=0; maxaveragebitrate=128000; stereo=1; sprop-stereo=1
a=rtpmap:103 ISAC/16000
a=rtpmap:104 ISAC/32000
a=rtpmap:9 G722/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:106 CN/32000
a=rtpmap:105 CN/16000
a=rtpmap:13 CN/8000
a=rtpmap:126 telephone-event/8000
a=rtcp:9 IN IP4 0.0.0.0
a=candidate:2020628043 1 udp 2122262783 99:99:99::99 43848 typ host generation 0 network-id 2
a=candidate:3659473419 1 udp 2122194687 192.168.0.14 42871 typ host generation 0 network-id 1
a=candidate:739204063 1 udp 1685987071 9.9.9.9 28538 typ srflx raddr 192.168.0.14 rport 42871 generation 0 network-id 1
a=candidate:921938619 1 tcp 1518283007 99:99:99::99 9 typ host tcptype active generation 0 network-id 2
a=candidate:2493308667 1 tcp 1518214911 192.168.0.14 9 typ host tcptype active generation 0 network-id 1
a=candidate:2864497556 1 udp 8265471 8.8.8.8 27051 typ relay raddr 9.9.9.9 rport 9195 generation 0 network-id 1
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:audio
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=rtcp-mux
a=rtcp-fb:111 transport-cc
a=maxptime:60
a=ssrc:2086776778 cname:aRmr28sJn0K8YkRd
a=ssrc:2086776778 msid:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f 26f9051d-6ef5-4edd-832d-cf24c0984d48
a=ssrc:2086776778 mslabel:ylzZ7gJKLJl9z42TpopAXmn9IqUw2t7bIr4f
a=ssrc:2086776778 label:26f9051d-6ef5-4edd-832d-cf24c0984d48
m=video 30754 UDP/TLS/RTP/SAVPF 100 101 116 117 96 97 98
c=IN IP4 4.5.6.7
a=rtpmap:100 VP8/90000
a=rtpmap:101 VP9/90000
a=rtpmap:116 red/90000
a=rtpmap:117 ulpfec/90000
a=rtpmap:96 rtx/90000
a=fmtp:96 apt=100
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=101
a=rtpmap:98 rtx/90000
a=fmtp:98 apt=116
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:geE9ccEENn+9yGMV
a=ice-pwd:hPaxcJRjbYCqWU6hZOUw+U0o
a=fingerprint:sha-256 7E:E7:64:8D:13:F1:0A:F5:18:55:DF:33:DC:02:AA:CA:8C:83:0E:39:20:AE:EC:F7:FF:04:BC:04:BB:5E:8B:84
a=setup:active
a=mid:video
a=extmap:2 urn:ietf:params:rtp-hdrext:toffset
a=extmap:3 http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time
a=extmap:4 urn:3gpp:video-orientation
a=rtcp-mux
a=rtcp-rsize
a=rtcp-fb:100 ccm fir
a=rtcp-fb:100 nack
a=rtcp-fb:100 nack pli
a=rtcp-fb:100 goog-remb
a=rtcp-fb:100 transport-cc
a=rtcp-fb:101 ccm fir
a=rtcp-fb:101 nack
a=rtcp-fb:101 nack pli
a=rtcp-fb:101 goog-remb
a=rtcp-fb:101 transport-cc

 +0ms
2016-06-28 17:39:50.266 jssip.js:22521 JsSIP:RTCSession receiveInviteResponse() +3ms
2016-06-28 17:39:53.711 jssip.js:22521 JsSIP:InviteClientTransaction Timer B expired for transaction z9hG4bK7958234 +3s
```