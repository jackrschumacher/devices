---
title: "Optiplex 7060 Micro"
tags: "Desktop"
---

# Dell Optiplex 7060 Micro

## Device information

### General Info
**Acquired:** 8/11/2026

### Hardware installed
**Motherboard:** Dell Inc. 0KYJ8C \
**CPU:** Intel i7-8700T \
**RAM:** 32 GB SODIMM, 2666 MT/S (16GB 3200 MT/S, 16GB 2666 MT/S) \
**Graphics:** CoffeeLake-S GT2 [UHD Graphics 630] \
**Storage:** Kingston NV3 500GB M.2 2280 NVMe SSD PCIe Gen 4, 256 GB BTO SATA SSD \
**Connectivity:** Intel Corporation Ethernet Connection (7) I219-LM (rev 10), Intel Corporation Cannon Lake PCH CNVi WiFi (rev 10) \
**Ports:** One USB 3.1 Gen 2 Type-C port with PowerShare (front), One USB 3.1 Gen 1 port with PowerShare (front), Headset port/Universal audio jack port (front), One line-out port (front), Four USB 3.1 Gen 1 ports (one supports,  Smart Power On) (rear), Two DisplayPorts 1.2 (rear), One RJ-45 (10/100/1000) connector (rear) \
**OS:** Ubuntu 26.04 LTS

### Overview
Device information from `fastfetch`

<details>
<summary>View device information</summary>

```
                             ....              jackr@saturn
              .',:clooo:  .:looooo:.           ------------
           .;looooooooc  .oooooooooo'          OS: Ubuntu 26.04.1 LTS (Resolute Raccoon) x86_64
        .;looooool:,''.  :ooooooooooc          Host: OptiPlex 7060
       ;looool;.         'oooooooooo,          Kernel: Linux 7.0.0-43-generic
      ;clool'             .cooooooc.  ,,       Uptime: 3 days, 12 hours, 45 mins
         ...                ......  .:oo,      Packages: 2280 (dpkg), 7 (flatpak), 21 (snap)
  .;clol:,.                        .loooo'     Shell: bash 5.3.9
 :ooooooooo,                        'ooool     Terminal: tmux 3.6
'ooooooooooo.                        loooo.    CPU: Intel(R) Core(TM) i5-8500T (6) @ 3.50 GHz
'ooooooooool                         coooo.    GPU: Intel UHD Graphics 630 @ 1.10 GHz [Integrated]
 ,loooooooc.                        .loooo.    Memory: 2.29 GiB / 30.64 GiB (7%)
   .,;;;'.                          ;ooooc     Swap: 0 B / 4.00 GiB (0%)
       ...                         ,ooool.     Disk (/): 62.70 GiB / 456.35 GiB (14%) - ext4
    .cooooc.              ..',,'.  .cooo.      Disk (/mnt/storage): 2.47 GiB / 233.67 GiB (1%) - ext4
      ;ooooo:.           ;oooooooc.  :l.       Local IP (eno2): 146.229.244.147/21
       .coooooc,..      coooooooooo.           Locale: en_US.UTF-8
         .:ooooooolc:. .ooooooooooo'
           .':loooooo;  ,oooooooooc
               ..';::c'  .;loooo:'
```
</details>

### System Topography
Generated with `lstopo`
<details>
<summary>View device information</summary>
<img src="/images/optiplex-7060-micro.png" alt="Name" />
</details>


## sbc-bench



<details>
<summary>i7-8700T results</summary>

```
# Dell Inc. OptiPlex 7060  / i7-8700T @ 2.40GHz

Tested with sbc-bench v0.9.72 on Mon, 30 Nov 2026 17:04:40 -0600.

### General information:

    Information courtesy of cpufetch:
    
    Name:                Intel Core i7-8700T
    Microarchitecture:   Coffee Lake
    Technology:          14nm
    Max Frequency:       4.000 GHz
    Cores:               6 cores (12 threads)
    AVX:                 AVX,AVX2
    FMA:                 FMA3
    L1i Size:            32KB (192KB Total)
    L1d Size:            32KB (192KB Total)
    L2 Size:             256KB (1.5MB Total)
    L3 Size:             12MB
    
    i7-8700T @ 2.40GHz, Kernel: x86_64, Userland: amd64
    
    CPU sysfs topology (clusters, cpufreq members, clockspeeds)
                     cpufreq   min    max
     CPU    cluster  policy   speed  speed   core type
      0        0        0      800    4000   Coffee Lake
      1        0        1      800    4000   Coffee Lake
      2        0        2      800    4000   Coffee Lake
      3        0        3      800    4000   Coffee Lake
      4        0        4      800    4000   Coffee Lake
      5        0        5      800    4000   Coffee Lake
      6        0        6      800    4000   Coffee Lake
      7        0        7      800    4000   Coffee Lake
      8        0        8      800    4000   Coffee Lake
      9        0        9      800    4000   Coffee Lake
     10        0       10      800    4000   Coffee Lake
     11        0       11      800    4000   Coffee Lake

31373 KB available RAM

### Policies (performance vs. idle consumption):

Status of performance related policies found below /sys:

    /sys/module/pcie_aspm/parameters/policy: [default] performance powersave powersupersave

### Clockspeeds (idle vs. heated up):

Before at 43.0Â°C:

    cpu0: OPP: 4000, Measured: 3981 

After at 66.0Â°C:

    cpu0: OPP: 4000, Measured: 3981 

### Performance baseline

  * memcpy: 15570.4 MB/s, memchr: 24455.6 MB/s, memset: 36968.6 MB/s
  * 16M latency: 43.03 38.27 44.59 36.91 46.92 49.88 52.03 48.47 
  * 128M latency: 76.41 74.26 77.44 77.31 76.29 73.89 78.46 78.02 
  * 7-zip MIPS (3 consecutive runs): 27982, 27982, 27894 (27950 avg), single-threaded: 4284
  * `aes-256-cbc     758119.06k  1054506.79k  1046704.73k  1081535.83k  1087545.34k  1089317.55k`
  * `aes-256-cbc     777702.25k  1016875.69k  1065250.30k  1075246.42k  1090748.42k  1085980.67k`

### PCIe and storage devices:

  * Intel CoffeeLake-S GT2 [UHD Graphics 630] (Onboard - Video): driver in use: i915
  * Intel 300/C240 Series Chipset Family USB 3.1 xHCI (Onboard - Other): driver in use: xhci_hcd
  * Intel 300/C240 Series Chipset Family CNVi Wi-Fi (Onboard - Ethernet): driver in use: iwlwifi
  * Intel 300/C240 Series Chipset Family Keyboard and Text (KT) Redirection (Onboard - Other): driver in use: serial
  * Intel 300/C240 Series Chipset Family SATA (AHCI) (Onboard - SATA): driver in use: ahci
  * Intel Ethernet Connection (7) I219-LM (Onboard - Ethernet): driver in use: e1000e
  * 465.8GB "KINGSTON SNV3S500G" SSD as /dev/nvme0: Speed 8GT/s (downgraded), Width x4, 0% worn out, drive temp: 32Â°C, ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+ PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1- L1_PM_Substates-  PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1-  
  * 238.5GB "SSD 256GB" SSD as /dev/sda: SATA 3.2, 6.0 Gb/s (current: 6.0 Gb/s), 0% worn out, drive temp: 40Â°C
  * Gigadevice GD25Q256 32MB SPI NOR flash, drivers in use: spi-nor/intel-spi

### Swap configuration:

  * /swap.img on /dev/nvme0n1p2: 4.0G (0K used)

### Software versions:

  * Ubuntu 26.04.1 LTS (resolute)
  * Compiler: /usr/bin/gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0 / x86_64-linux-gnu
  * OpenSSL 3.5.5, built on 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)    

### Kernel info:

  * `/proc/cmdline: BOOT_IMAGE=/boot/vmlinuz-7.0.0-44-generic root=UUID=70814f1e-575b-4530-b9a5-e83f78c51dc7 ro quiet splash drm_kms_helper.poll=0 crashkernel=2G-4G:320M,4G-32G:512M,32G-64G:1024M,64G-128G:2048M,128G-:4096M`
  * Vulnerability Gather data sampling:      Vulnerable
  * Vulnerability Itlb multihit:             KVM: Mitigation: Split huge pages
  * Vulnerability L1tf:                      Mitigation; PTE Inversion; VMX conditional cache flushes, SMT vulnerable
  * Vulnerability Mds:                       Mitigation; Clear CPU buffers; SMT vulnerable
  * Vulnerability Meltdown:                  Mitigation; PTI
  * Vulnerability Mmio stale data:           Mitigation; Clear CPU buffers; SMT vulnerable
  * Vulnerability Retbleed:                  Mitigation; IBRS
  * Vulnerability Spec store bypass:         Mitigation; Speculative Store Bypass disabled via prctl
  * Vulnerability Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  * Vulnerability Srbds:                     Mitigation; Microcode
  * Vulnerability Tsx async abort:           Mitigation; TSX disabled
  * Vulnerability Vmscape:                   Mitigation; IBPB before exit to userspace
  * Kernel 7.0.0-44-generic / CONFIG_HZ=1000

```


</details>

<details>
<summary>Dual-Channel memory results</summary>

```
# Dell Inc. OptiPlex 7060  / i5-8500T @ 2.10GHz

Tested with sbc-bench v0.9.72 on Thu, 05 Nov 2026 00:35:23 -0600.

### General information:

    Information courtesy of cpufetch:
    
    Name:                Intel Core i5-8500T
    Microarchitecture:   Coffee Lake
    Technology:          14nm
    Max Frequency:       3.500 GHz
    Cores:               6 cores
    AVX:                 AVX,AVX2
    FMA:                 FMA3
    L1i Size:            32KB (192KB Total)
    L1d Size:            32KB (192KB Total)
    L2 Size:             256KB (1.5MB Total)
    L3 Size:             9MB
    
    i5-8500T @ 2.10GHz, Kernel: x86_64, Userland: amd64
    
    CPU sysfs topology (clusters, cpufreq members, clockspeeds)
                     cpufreq   min    max
     CPU    cluster  policy   speed  speed   core type
      0        0        0      800    3500   Coffee Lake
      1        0        1      800    3500   Coffee Lake
      2        0        2      800    3500   Coffee Lake
      3        0        3      800    3500   Coffee Lake
      4        0        4      800    3500   Coffee Lake
      5        0        5      800    3500   Coffee Lake

31375 KB available RAM

### Policies (performance vs. idle consumption):

Status of performance related policies found below /sys:

    /sys/module/pcie_aspm/parameters/policy: [default] performance powersave powersupersave

### Clockspeeds (idle vs. heated up):

Before at 45.0Â°C:

    cpu0: OPP: 3500, Measured: 3460      (-1.1%)

After at 67.0Â°C:

    cpu0: OPP: 3500, Measured: 3467 

### Performance baseline

  * memcpy: 14570.5 MB/s, memchr: 21488.6 MB/s, memset: 36932.1 MB/s
  * 16M latency: 55.98 52.66 54.09 52.19 53.29 58.38 64.94 60.16 
  * 128M latency: 83.38 80.76 81.21 79.63 80.63 80.55 82.33 83.89 
  * 7-zip MIPS (3 consecutive runs): 19970, 20363, 20197 (20180 avg), single-threaded: 3789
  * `aes-256-cbc     690140.76k   923340.61k   931948.97k   938481.66k   939013.46k   939775.32k`
  * `aes-256-cbc     707178.56k   918146.77k   935679.57k   937556.99k   940378.79k   947541.33k`

### PCIe and storage devices:

  * Intel CoffeeLake-S GT2 [UHD Graphics 630] (Onboard - Video): driver in use: i915
  * Intel 300/C240 Series Chipset Family USB 3.1 xHCI (Onboard - Other): driver in use: xhci_hcd
  * Intel 300/C240 Series Chipset Family CNVi Wi-Fi (Onboard - Ethernet): driver in use: iwlwifi
  * Intel 300/C240 Series Chipset Family Keyboard and Text (KT) Redirection (Onboard - Other): driver in use: serial
  * Intel 300/C240 Series Chipset Family SATA (AHCI) (Onboard - SATA): driver in use: ahci
  * Intel Ethernet Connection (7) I219-LM (Onboard - Ethernet): driver in use: e1000e
  * 465.8GB "KINGSTON SNV3S500G" SSD as /dev/nvme0: Speed 8GT/s (downgraded), Width x4, 0% worn out, drive temp: 34Â°C, ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+ PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1- L1_PM_Substates-  PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1-  
  * 238.5GB "SSD 256GB" SSD as /dev/sda: SATA 3.2, 6.0 Gb/s (current: 6.0 Gb/s), 0% worn out, drive temp: 40Â°C
  * Gigadevice GD25Q256 32MB SPI NOR flash, drivers in use: spi-nor/intel-spi

### Swap configuration:

  * /swap.img on /dev/nvme0n1p2: 4.0G (636K used)

### Software versions:

  * Ubuntu 26.04.1 LTS (resolute)
  * Compiler: /usr/bin/gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0 / x86_64-linux-gnu
  * OpenSSL 3.5.5, built on 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)    

### Kernel info:

  * `/proc/cmdline: BOOT_IMAGE=/boot/vmlinuz-7.0.0-42-generic root=UUID=70814f1e-575b-4530-b9a5-e83f78c51dc7 ro quiet splash drm_kms_helper.poll=0 crashkernel=2G-4G:320M,4G-32G:512M,32G-64G:1024M,64G-128G:2048M,128G-:4096M`
  * Vulnerability Gather data sampling:      Vulnerable
  * Vulnerability Itlb multihit:             KVM: Mitigation: Split huge pages
  * Vulnerability L1tf:                      Mitigation; PTE Inversion; VMX conditional cache flushes, SMT disabled
  * Vulnerability Mds:                       Mitigation; Clear CPU buffers; SMT disabled
  * Vulnerability Meltdown:                  Mitigation; PTI
  * Vulnerability Mmio stale data:           Mitigation; Clear CPU buffers; SMT disabled
  * Vulnerability Retbleed:                  Mitigation; IBRS
  * Vulnerability Spec store bypass:         Mitigation; Speculative Store Bypass disabled via prctl
  * Vulnerability Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  * Vulnerability Srbds:                     Mitigation; Microcode
  * Vulnerability Tsx async abort:           Mitigation; TSX disabled
  * Vulnerability Vmscape:                   Mitigation; IBPB before exit to userspace
  * Kernel 7.0.0-42-generic / CONFIG_HZ=1000
	
```

</details>

<details>
<summary>Single channel Memory Results</summary>

```
# Dell Inc. OptiPlex 7060  / i5-8500T @ 2.10GHz

Tested with sbc-bench v0.9.72 on Sat, 29 Aug 2026 14:15:11 -0500.

### General information:

    Information courtesy of cpufetch:
    
    Name:                Intel Core i5-8500T
    Microarchitecture:   Coffee Lake
    Technology:          14nm
    Max Frequency:       3.500 GHz
    Cores:               6 cores
    AVX:                 AVX,AVX2
    FMA:                 FMA3
    L1i Size:            32KB (192KB Total)
    L1d Size:            32KB (192KB Total)
    L2 Size:             256KB (1.5MB Total)
    L3 Size:             9MB
    
    i5-8500T @ 2.10GHz, Kernel: x86_64, Userland: amd64
    
    CPU sysfs topology (clusters, cpufreq members, clockspeeds)
                     cpufreq   min    max
     CPU    cluster  policy   speed  speed   core type
      0        0        0      800    3500   Coffee Lake
      1        0        1      800    3500   Coffee Lake
      2        0        2      800    3500   Coffee Lake
      3        0        3      800    3500   Coffee Lake
      4        0        4      800    3500   Coffee Lake
      5        0        5      800    3500   Coffee Lake

15271 KB available RAM

### Policies (performance vs. idle consumption):

Status of performance related policies found below /sys:

    /sys/module/pcie_aspm/parameters/policy: [default] performance powersave powersupersave

### Clockspeeds (idle vs. heated up):

Before at 45.0°C:

    cpu0: OPP: 3500, Measured: 3460      (-1.1%)

After at 65.0°C:

    cpu0: OPP: 3500, Measured: 3454      (-1.3%)

### Performance baseline

  * memcpy: 8294.9 MB/s, memchr: 8939.2 MB/s, memset: 12673.2 MB/s
  * 16M latency: 60.37 53.03 53.93 55.45 55.55 58.22 63.21 62.56 
  * 128M latency: 79.88 81.86 81.90 78.28 79.14 80.03 81.65 85.93 
  * 7-zip MIPS (3 consecutive runs): 18923, 18908, 19480 (19100 avg), single-threaded: 3509
  * `aes-256-cbc     708477.93k   904886.76k   919933.27k   930003.63k   945954.82k   931348.48k`
  * `aes-256-cbc     724460.61k   880769.92k   880596.82k   933504.34k   938874.20k   945198.42k`

### PCIe and storage devices:

  * Intel CoffeeLake-S GT2 [UHD Graphics 630] (Onboard - Video): driver in use: i915
  * Intel 300/C240 Series Chipset Family USB 3.1 xHCI (Onboard - Other): driver in use: xhci_hcd
  * Intel 300/C240 Series Chipset Family CNVi Wi-Fi (Onboard - Ethernet): driver in use: iwlwifi
  * Intel 300/C240 Series Chipset Family Keyboard and Text (KT) Redirection (Onboard - Other): driver in use: serial
  * Intel 300/C240 Series Chipset Family SATA (AHCI) (Onboard - SATA): driver in use: ahci
  * Intel Ethernet Connection (7) I219-LM (Onboard - Ethernet): driver in use: e1000e
  * 465.8GB "KINGSTON SNV3S500G" SSD as /dev/nvme0: Speed 8GT/s (downgraded), Width x4, 0% worn out, drive temp: 36°C, ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+ PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1- L1_PM_Substates-  PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1-  
  * 238.5GB "SSD 256GB" SSD as /dev/sda: SATA 3.2, 6.0 Gb/s (current: 6.0 Gb/s), 0% worn out, drive temp: 40°C
  * Gigadevice GD25Q256 32MB SPI NOR flash, drivers in use: spi-nor/intel-spi

### Swap configuration:

  * /swap.img on /dev/nvme0n1p2: 4.0G (0K used)

### Software versions:

  * Ubuntu 26.04.1 LTS (resolute)
  * Compiler: /usr/bin/gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0 / x86_64-linux-gnu
  * OpenSSL 3.5.5, built on 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)    

### Kernel info:

  * `/proc/cmdline: BOOT_IMAGE=/boot/vmlinuz-7.0.0-30-generic root=UUID=70814f1e-575b-4530-b9a5-e83f78c51dc7 ro quiet splash crashkernel=2G-4G:320M,4G-32G:512M,32G-64G:1024M,64G-128G:2048M,128G-:4096M`
  * Vulnerability Gather data sampling:      Vulnerable
  * Vulnerability Itlb multihit:             KVM: Mitigation: Split huge pages
  * Vulnerability L1tf:                      Mitigation; PTE Inversion; VMX conditional cache flushes, SMT disabled
  * Vulnerability Mds:                       Mitigation; Clear CPU buffers; SMT disabled
  * Vulnerability Meltdown:                  Mitigation; PTI
  * Vulnerability Mmio stale data:           Mitigation; Clear CPU buffers; SMT disabled
  * Vulnerability Retbleed:                  Mitigation; IBRS
  * Vulnerability Spec store bypass:         Mitigation; Speculative Store Bypass disabled via prctl
  * Vulnerability Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  * Vulnerability Srbds:                     Mitigation; Microcode
  * Vulnerability Tsx async abort:           Mitigation; TSX disabled
  * Vulnerability Vmscape:                   Mitigation; IBPB before exit to userspace
  * Kernel 7.0.0-30-generic / CONFIG_HZ=1000
```
</details>

## Geekbench 7 

### With i7-8700T

#### CPU

Using Geekbench version `7.1.0`

| Single Core | Multi-Core |
| :---------: | :--------: |
| 1440 | 5515 |

[Geekbench CPU result link](https://browser.geekbench.com/v7/cpu/998658)

#### GPU

| Backend API |                    Compute Score                    |
| :---------: | :-------------------------------------------------: |
|   OpenCL    | [4663](https://browser.geekbench.com/v7/gpu/456719) |
|   Vulkan    | [4617](https://browser.geekbench.com/v7/cpu/998658) |

### Dual Channel Memory (32 GB)

#### CPU

Using Geekbench version `7.1.0`

| Single Core | Multi-Core |
| :---------: | :--------: |
|    1246     |    5174    |

[Geekbench CPU result link](https://browser.geekbench.com/v7/cpu/805498)

#### GPU

| Backend API |                    Compute Score                    |
| :---------: | :-------------------------------------------------: |
|   OpenCL    | [4741](https://browser.geekbench.com/v7/gpu/364556) |
|   Vulkan    | [4347](https://browser.geekbench.com/v7/gpu/364575) |

### Single Channel Memory (16GB)

Using Geekbench version `7.0.0`

#### CPU

| Single Core | Multi-Core |
| :---------: | :--------: |
| 1227 | 4379 |

[Geekbench CPU result link](https://browser.geekbench.com/v7/cpu/233506)

#### GPU

| Backend API | Compute Score |
| :---------: | :--------: |
| OpenCL | [4218](https://browser.geekbench.com/v7/gpu/113507) |
| Vulkan | [4028](https://browser.geekbench.com/v7/gpu/113541) |



## Maintenance

* (8/18/2026) Installed Kingston NV3 500GB M.2 2280 NVMe SSD
* (8/20/2026) Installed [copper heatsink](https://www.amazon.com/dp/B0CWNLNQY1?ref=ppx_yo2ov_dt_b_fed_asin_title) for NVMe drive
* (10/14/2026) Installed Samsung 16GB DDR4 3200MHz PC4-3200AA 1Rx8 SODIMM

## Issues

* 

## Notes

* [Graphics Drivers install and permissions](https://gist.github.com/jackrschumacher/97a2b93dbf785f664bfe58ad29c270f0)

