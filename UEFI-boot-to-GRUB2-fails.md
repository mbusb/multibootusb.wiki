# Symptom

GRUB2 can be booted from UEFI-only configuration, but falls into the shell and thus does not enter "normal" mode (i.e. the menu is not shown). 

# Overview on Reported Cases

| Reporter | Github Issue | With error messages | Used USB3.0 version | Additional Comments |
| ----------------|------------|--------------------|--------------------|-----------------------|
| tobiasBora | [#242](https://github.com/mbusb/multibootusb/issues/242) | no | pen: unknown, port: USB3.0 | works in USB2.0 slot, `ls` hanging for ~1min both in USB3.0 and USB2.0 port |
| martinedelbrock | [#242](https://github.com/mbusb/multibootusb/issues/242) | no | pen: USB2.0, port: most likely USB2.0 | self-fixed in the meantime |
| eaglerainbow | [#242](https://github.com/mbusb/multibootusb/issues/242) | no | pen: USB3.0, port: USB2.0 and USB3.0 | reproducable both after warm- and cold-boot |
| EnforcerZhukov | [#209](https://github.com/mbusb/multibootusb/issues/209) | no | unknown | |
| openprivacy | [#209](https://github.com/mbusb/multibootusb/issues/209) | no | pen: USB3.0, port: unknown | |
| inthought | [#209](https://github.com/mbusb/multibootusb/issues/209) | no | unknown | tested on HP & Dell notebook |
| prudx | [#209](https://github.com/mbusb/multibootusb/issues/209) | no | unknown | tested on Lenovo notebook |
| Honiix | [#209](https://github.com/mbusb/multibootusb/issues/209) | no | unknown | has access to many HP and Lenovo notebooks for tests |
| nerijus | [#209](https://github.com/mbusb/multibootusb/issues/209)/[#239](https://github.com/mbusb/multibootusb/issues/239) | yes (at runtime of multibootusb) | unknown | | |
| randyrandersn | [#186](https://github.com/mbusb/multibootusb/issues/186) | no | unknown | | |
| berturion | [#186](https://github.com/mbusb/multibootusb/issues/186) | no | unknown | | | 
| derEremit | [#165](https://github.com/mbusb/multibootusb/issues/165) | no | pen: USB3.0, port: USB3.0 | | | 
| dezmondgoff | [#165](https://github.com/mbusb/multibootusb/issues/165) | no | unknown | | | 
| gene1wood | [#165](https://github.com/mbusb/multibootusb/issues/165) | no | unknown | reproducible each time after having started an OS / warm-boot situation <br />cold-boot situation: ok | 
