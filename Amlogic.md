# Amlogic

The Development Model of vendor Kernel: Linux/Android Kernel with various vendor patches. No mainlining effort, probably due to target OS and SoC hw market of Android TV Boxes.

| SOC | Codename or internal name | List of common HW| Vendor Kernel | Vendor EOS or EOL | Mainline | Mainline notes | HW manufacturer kernel
|---|---|---|---|---|---|---|---|
|S805| Meson8b | Odroid-C0, C1, C1+ |3.10| No (>2019) | some | limited HW due to missing Mainline MALI 450| https://github.com/hardkernel | 
|S905| GXBB | Odroid-C2 | 3.14 | No (>2019) | more | ... missing Mainline MALI 450| https://github.com/hardkernel |

## Manufacturer Resources
* Forum: https://forum.odroid.com/
* Wiki: https://wiki.odroid.com/

## Manufacturer Distro:
[Ubuntu 18.04 "LTS" with 3.10.107](https://wiki.odroid.com/odroid-c1/os_images/ubuntu/ubuntu)

## Other Distros C1/C2:
* Archlinuxarm: https://archlinuxarm.org/platforms/armv7/amlogic/odroid-c1
* Coreelec,Libreelec:  https://libreelec.tv/ , https://coreelec.org/
* Armbian : https://www.armbian.com/odroid-c2/

## Kernel Information

Amlogic does not commit to mainline so patches should be found more easily.
`git log --all --author "*@amlogic.com"`

Amlogic does use some Android Kernel modifications too see first commit after 3.10 tag
`git show aca50f226d2a135774ba8681f49d907ab6e48829`

Git history is mostly organized as Linux Tag 3.10.x -> Amlogic Patches -> Stable Patches -> next Linux Tag 3.10.x+1 -> Amlogic Patches ...

Some Amlogic patches have internal (?) Numbers.
`PD#<Number>` . In 3.10 not continuous from PD#80424 around ~1500 patchnumber to PD#147568.

There are 5965 patches from 

`aml-3.10 8bb495e3f02401ee6f76d1b1d77f3ac9f079e376 at 2013-06-30 Torvalds 3.10 Tag` [upstream at git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?h=v3.10&id=8bb495e3f02401ee6f76d1b1d77f3ac9f079e376)
to the last commit

`aml-3.10 c714a87f0794b02cc96862d1148a69c58d37df99 at 2017-07-14 , PD#147568`

## Abbreviations
* SOC ... System on Chip 
* EOS ... End of Sale
* EOL ... End of Life 
