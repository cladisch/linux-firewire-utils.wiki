# database of PHY device IDs

## PHY device IDs

**00000e: [Fujitsu](http://www.fujitsu.com/)**
* 00000e:086613 MB86613

**00004c: [NEC](http://www.nec.co.jp/)**
* 00004c:000201 PD728xx “OrangeLink”
* 00004c:050160 PD72873 “Firewarden”

**00053d: Agere (now ~~[LSI](http://www.lsi.com/)~~ [Avago](http://www.avagotech.com/))**
* 00053d:0533xx [FW533E “TrueFire”](http://www.lsi.com/products/personal-connectivity/pages/ieee-1394-interfaces.aspx)
* 00053d:0643xx FW643 “TrueFire”
* 00053d:0643xx [FW643E “TrueFire”](http://www.lsi.com/products/personal-connectivity/pages/ieee-1394-interfaces.aspx)
* 00053d:0843xx FW843

**000cc2: ControlNet India** (chip design for O2Micro)
* 000cc2:401104 OZxxx

**001163: [System S.p.A.](http://www.system-group.it/)**
(actually from [VIA](http://www.via.com.tw/), but with a wrong ID)
* 001163:306001 [VT6306 “Fire”](http://www.via.com.tw/en/products/peripherals/1394/vt6306l/)
* 001163:306001 [VT6307 “Fire IIM”](http://www.via.com.tw/en/products/peripherals/1394/vt6307ls/)
* 001163:306001 [VT6308 “Fire IIM”](http://www.via.com.tw/en/products/peripherals/1394/vt6308ps/)
* 001163:306001 [VT6312 “Fire”](http://www.via.com.tw/en/products/peripherals/1394/vt6312/)
* 001163:306001 [VT6315 “Fire”](http://www.via.com.tw/en/products/peripherals/1394/vt6315/)
* 001163:306001 [VT6320 “Fire”](http://www.via.com.tw/en/products/peripherals/1394/vt6320/)
* 001163:306001 [VT6325 “Fire”](http://www.via.com.tw/en/products/peripherals/1394/vt6325/)
* 001163:306001 [VT6330 “Fire”](http://www.via.com.tw/en/products/peripherals/1394/vt6330/)

**001454: Symwave (now [Microchip](http://www.microchip.com/))**
* 001454:003181 SW3080 “FirePHY”

**001b8c: [JMicron](http://www.jmicron.com/)**
* 001b8c:038100 [JMB381](http://www.jmicron.com/JMB38X.html)

**004063: [VIA](http://www.via.com.tw/)**
(see above)

**00601d: Lucent (now ~~[LSI](http://www.lsi.com/)~~ [Avago](http://www.avagotech.com/))**
* 00601d:0322xx [FW322 “TrueFire”](http://www.lsi.com/products/personal-connectivity/pages/ieee-1394-interfaces.aspx)
* 00601d:0323xx [FW323 “TrueFire”](http://www.lsi.com/products/personal-connectivity/pages/ieee-1394-interfaces.aspx)
* 00601d:0802xx [FW802 “TrueFire”](http://www.lsi.com/products/personal-connectivity/pages/ieee-1394-interfaces.aspx)

**006037: Philips (now [NXP](http://www.nxp.com/))**
* 006037:412801 PDI1394P25
* 006037:422001 PDI1394P23
* 006037:4239x0 PDI1394P24
* 006037:431000 PDI1394P21
* 006037:431100 PDI1394P22

**00c02d: [Fujifilm](http://www.fujifilm.com/)**
* 00c02d:303562 MD8405B
* 00c02d:303565 MD8405E

**080028: [Texas Instruments](http://www.ti.com/)**
* 080028:42308a [TSB41LV02A](http://www.ti.com/product/tsb41lv02a)
* 080028:424296 [TSB41AB1](http://www.ti.com/product/tsb41ab1)
* 080028:424296 [TSB41AB2](http://www.ti.com/product/tsb41ab2)
* 080028:424499 [TSB43AB22 “iOHCI-Lynx”](http://www.ti.com/product/tsb43ab22)
* 080028:424499 [TSB43AB22A “iOHCI-Lynx”](http://www.ti.com/product/tsb43ab22a)
* 080028:424729 [XIO2200A](http://www.ti.com/product/xio2200a)
* 080028:434195 [TSB41AB3](http://www.ti.com/product/tsb41ab3)
* 080028:434502 [TSB43AB23](http://www.ti.com/product/tsb43ab23)
* 080028:434615 [TSB43CB43A “iceLynx Micro”](http://www.ti.com/product/tsb43cb43a)
* 080028:46318a [TSB41LV06A](http://www.ti.com/product/tsb41lv06a)
* 080028:831304 [TSB81BA3](http://www.ti.com/product/tsb81ba3)
* 080028:831304 TSB81BA3A
* 080028:831306 [TSB81BA3D](http://www.ti.com/product/tsb81ba3d)
* 080028:831307 [TSB81BA3E](http://www.ti.com/product/tsb81ba3e)
* 080028:831307 [XIO2213A “Cheetah Express”](http://www.ti.com/product/xio2213a)
* 080028:831307 [XIO2213B “Cheetah Express”](http://www.ti.com/product/xio2213b)
* 080028:833005 [TSB41BA3D](http://www.ti.com/product/tsb41ba3d)

**10005a: [IBM](http://www.ibm.com/)**
* 10005a:21860x IBM21S860
* 10005a:21861x IBM21S861
* 10005a:21862x IBM21S862

## What is a PHY?
A PHY connects the controller to the actual ports and manages the low-level electrical details.

Most motherboard and add-on card controllers have the PHY integrated in the same chip;
most embedded devices have a separate PHY chip, often from TI.

For example, for a PCI FireWire controller, the chip model is identified by its PCI ID on the PCI side (shown by `lspci`), and by its !FireWire ID on the FireWire side (shown by `lsfirewirephy`):
<pre>
      PCI(e) bus  +------------++-----+   FireWire bus
... --+----+------| controller || PHY |----+-----+----- ...
      |    |      +------------++-----+    |     |
     ...  ...                             ...   ...
</pre>

## How to add new entries
Run `lsfirewirephy` to get a list of PHY vendor/device IDs.

Please post the numbers and the chip name to the [linux1394-devel mailing list](mailto:linux1394-devel@lists.sourceforge.net) or send them directly to [me](mailto:clemens@ladisch.de).