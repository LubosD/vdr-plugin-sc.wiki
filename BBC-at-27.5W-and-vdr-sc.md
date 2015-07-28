The changes in this repository allows you to use vdr-sc in conjunction with the BBC transponder at 27.5W.

## Why is this needed?

In order to make it harder to receive this transponder, the Program Map Tables (PMTs) broadcast on this transponder are either missing, encrypted or lack CAID information. This is non-standard behavior, which complicates a few things:

* scan-s2 is unable to list the channels on this transponder.
* vdr-sc doesn't detect a valid encryption system and hence refuses to decrypt any channels.

## How is this solved?

This version of vdr-sc supports custom PMTs stored in a file, typically something like ````/etc/vdr/plugins/sc/pmt.conf````. You can see its syntax in ````examples/pmt.conf.example````. These supply the missing information to vdr-sc and decryption may start working, provided that you have the right key.

## The right files

This is the ````pmt.conf```` file you need for BBC-SATBACK @ 27.5W:
````
11495:v:S27.5W:4220 2600:4101:4102,4106:4105
11495:v:S27.5W:17540 2600:6601:6602,6606:6605
11495:v:S27.5W:17472 2600:6101:6102,6106:6105
11495:v:S27.5W:4164 2600:101:102,106:105
11495:v:S27.5W:4287 2600:201:202,206:205
11495:v:S27.5W:4352 2600:501:502,506:505
11495:v:S27.5W:4288 2600:301:302,306:305
11495:v:S27.5W:4544 2600:401:402,406:405
11495:v:S27.5W:4608 2600:301:302,306:305
11495:v:S27.5W:4672 2600:401:402,406:405
11495:v:S27.5W:17920 2600:7001:7002,7006:7005
11495:v:S27.5W:17664 2600:6301:6302,6306:6305
11495:v:S27.5W:17608 2600:6201:6202,6206:6205

````

This is the channel list you need for VDR's ````channels.conf````:
````
BBC One HD;BBC:11495:vC910M2O35S0:S27.5W:44100:6601=27:6602=eng,6606=NAR:6605:2600:17540:1:4096:0
BBC Two HD;BBC:11495:vC910M2O35S0:S27.5W:44100:6101=27:6102=eng,6106=NAR:6105:2600:17472:1:4096:0
BBC One England;BBC:11495:vC910M2O35S0:S27.5W:44100:101=2:102=eng,106=NAR:105:2600:4164:1:4096:0
BBC One Scot;BBC:11495:vC910M2O35S0:S27.5W:44100:4101=2:4102=eng,4106=NAR:4105:2600:4220:1:4096:0
BBC Two England;BBC:11495:vC910M2O35S0:S27.5W:44100:201=2:202=eng,206=NAR:205:2600:4287:1:4096:0
BBC NEWS;BBC:11495:vC910M2O35S0:S27.5W:44100:501=2:502=eng,506=NAR:505:2600:4352:1:4096:0
BBC Three;BBC:11495:vC910M2O35S0:S27.5W:44100:301=2:302=eng,306=NAR:305:2600:4288:1:4096:0
BBC Four;BBC:11495:vC910M2O35S0:S27.5W:44100:401=2:402=eng,406=NAR:405:2600:4544:1:4096:0
CBBC;BBC:11495:vC910M2O35S0:S27.5W:44100:301=2:302=eng,306=NAR:305:2600:4608:1:4096:0
CBeebies;BBC:11495:vC910M2O35S0:S27.5W:44100:401=2:402=eng,406=NAR:405:2600:4672:1:4096:0
BBC Three HD;BBC:11495:vC910M2O35S0:S27.5W:44100:7001=27:7002=eng,7006=NAR:7005:2600:17920:1:4096:0
Channel 4 London HD;BBC:11495:vC910M2O35S0:S27.5W:44100:6301=27:6302=eng,6306=NAR:6305:2600:17664:1:4096:0
ITV 1 Central West HD;BBC:11495:vC910M2O35S0:S27.5W:44100:6201=27:6202=eng,6206=NAR:6205:2600:17608:1:4096:0
````

## Adding the right key into SoftCam.Key

Say you have the correct BISS key for a channel, how do you use it with vdr-plugin-sc? Assuming that the right key is ````0011223344556677````, then you need to add the following into SoftCam.Key:

````
X 2600 11495:v:S27.5W:17540 00112233445566770011223344556677
X 2600 11495:v:S27.5W:17472 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4164 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4287 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4352 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4288 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4544 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4220 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4608 00112233445566770011223344556677
X 2600 11495:v:S27.5W:4672 00112233445566770011223344556677
X 2600 11495:v:S27.5W:17920 00112233445566770011223344556677
X 2600 11495:v:S27.5W:17664 00112233445566770011223344556677
X 2600 11495:v:S27.5W:17608 00112233445566770011223344556677
````

* Yes, the BISS key is extended to double length by appending the key to itself.
* Yes, the line must be repeated for every SID.

## TODO

* Add missing channels (esp. radios).
* "TS" streams from vdr-streamdev-server not understood by VLC (expects valid PMT). "PES" streams work fine. XVDR also seems to have issues.
* Solve issues with HD channels (VDR says "no useful data seen" even in "PES" streams). Could by caused by custom PMT's PID type being set to MPEG 2?
