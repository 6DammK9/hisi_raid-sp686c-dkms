# Changelog of the source file #

## 261203 ##

- Motivation: Breaking changes occured. It could be catastrophic once it goes reboot with the failed dkms build.
  - [CVE-2026-99157](https://ubuntu.com/security/CVE-2026-99157) bumped `6.8.0-142-generic` to `6.8.0-151-generic`.
  - *Aided with GPT-5.5* From the description, the new variable `dd_job_size` is expected to be `SCSI_SENSE_BUFFERSIZE`.
  - `bsg_setup_queue` in [bsg-lib.c](https://codebrowser.dev/linux/linux/block/bsg-lib.c.html) has added an additional parameter, which prevents the unpatched driver build.
  - Then it cascades to the postinstall hook in `dkms`, and saw the warning message by a random `apt install`.

- log: [261203-make-v.log](./hisi_raid/logs/261203-make-v.log)

```sh
sudo apt-mark hold linux-generic linux-image-generic linux-headers-generic
apt-mark showhold
sudo apt-mark unhold linux-generic linux-image-generic linux-headers-generic
```

### Proposed fix ###

- It passed the `dmks build`, however the machine is in production already, which is not suitable to experiment anymore:

```c
#include <linux/version.h>
// Now it is ubuntu only
#include <generated/utsrelease.h>

// Many lines later...

	//New: 6.8.0-151, CVE-2026-99157, gpt-5.5
	//No need for 6.8.0-142
	//Note: LINUX_VERSION_CODE == KERNEL_VERSION(6,8,12) == 395276
	#if defined(UTS_UBUNTU_RELEASE_ABI) && \
		LINUX_VERSION_CODE >= KERNEL_VERSION(6, 8, 0) && \
		UTS_UBUNTU_RELEASE_ABI >= 151
			hdev->bsg_queue = bsg_setup_queue(&shost->shost_gendev, bsg_name,
											hiraid_bsg_dispatch, NULL,
											hiraid_get_max_cmd_size(hdev),
											SCSI_SENSE_BUFFERSIZE);
	#else
			hdev->bsg_queue = bsg_setup_queue(&shost->shost_gendev, bsg_name,
											hiraid_bsg_dispatch, NULL,
											hiraid_get_max_cmd_size(hdev));
	#endif
```

- Notice that `LINUX_VERSION_CODE` does not match. By `pragma` debug, $395276 = 6 * 65536 + 8 * 256 + 12$ which is definitely not `6.8.0`.

```c
#ifdef UTS_UBUNTU_RELEASE_ABI
#warning UTS_UBUNTU_RELEASE_ABI is defined
#else
#warning UTS_UBUNTU_RELEASE_ABI is NOT defined
#endif

#define STR1(x) #x
#define STR(x) STR1(x)

#pragma message "LINUX_VERSION_CODE=" STR(LINUX_VERSION_CODE)
#pragma message "KERNEL_VERSION_6_8_0=" STR(KERNEL_VERSION(6, 8, 0))

#ifdef UTS_UBUNTU_RELEASE_ABI
#pragma message "UTS_UBUNTU_RELEASE_ABI=" STR(UTS_UBUNTU_RELEASE_ABI)
#endif
```

```sh
sudo make V=1 -j1 \
  KERNELRELEASE=6.8.0-151-generic \
  -C /lib/modules/6.8.0-151-generic/build \
  M=/usr/src/hiraid-2.1.0.1 \
  ARCH=arm64 \
  CROSS_COMPILE=aarch64-linux-gnu- \
  modules
```

```c
/usr/src/hiraid-2.1.0.1/hiraid_main.c:4361:9: note: ‘#pragma message: LINUX_VERSION_CODE=395276’
 4361 | #pragma message "LINUX_VERSION_CODE=" STR(LINUX_VERSION_CODE)
      |         ^~~~~~~
/usr/src/hiraid-2.1.0.1/hiraid_main.c:4362:9: note: ‘#pragma message: KERNEL_VERSION_6_8_0=(((6) << 16) + ((8) << 8) + ((0) > 255 ? 255 : (0)))’
 4362 | #pragma message "KERNEL_VERSION_6_8_0=" STR(KERNEL_VERSION(6, 8, 0))
      |         ^~~~~~~
/usr/src/hiraid-2.1.0.1/hiraid_main.c:4365:9: note: ‘#pragma message: UTS_UBUNTU_RELEASE_ABI=151’
 4365 | #pragma message "UTS_UBUNTU_RELEASE_ABI=" STR(UTS_UBUNTU_RELEASE_ABI)
```
