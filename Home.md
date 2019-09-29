# Overview
Optimus Primer is my own personal take on GPU switching in hybrid setups using Nvidia Optimus, intended for use on Arch Linux -- although probably just as applicable to other distributions.

Optimus Primer is a simple Ruby application allowing the user to either select nvidia or intel modes, with the correct GPU used for rendering upon reboot.  I have avoided any attempts at GPU switching involving a patched GDM (a la Ubuntu), alternate display managers, etc for now -- opting to keep it simple, as my own use case does not require switching GPU very often.

My aim was to provide a simple tool with minimal dependencies, configurability, and an emphasis on power management options for those of us wanting to squeeze maximum battery life out of our laptops when the dedicated Nvidia GPU is not in use.

The tool was developed for Arch Linux running on a HP ZBook Studio x360 G5 (with a Quadro P2000).  Out of the box configuration is for this setup -- "works on my machine"..

# Installation

You are best to run make, as this will install the gem, bin script on $PATH, and required config files:
`# make`

# Usage:

`sudo optimus-primer --mode intel|nvidia`

After which, a reboot will use the selected GPU

# Configuration
See _/etc/optimus_primer/primer.conf_.  Each configuration option can be `enabled`, and the `source` file containing the desired config will be copied to the `dest` path

## `nvidia`

### `blacklisting` 
modprobe.d file used for blacklisting the nvidia kernel modules when in intel mode.  I have set `install` option for the various modules to `/bin/true`, as I found on my machine, despite blacklisting, the `nvidia` module was still loading (XOrg?)

### `xorg`
Nvidia XOrg configuration when in nvidia mode
### `power_management`
Enables power management feature via udev rule for the Nvidia GPU when in intel mode, and removes other Nvidia devices.  Equivalent to _/sys/bus/pci/devices/<ID>/power/control_ being set to auto.  This isn't really needed if you're using ACPI and then removing the PCI device (see below) -- however, I still allow this udev rule, so power management can be enabled in case a PCI rescan is triggered and the Nvidia GPU is re-added into the system.

### `acpi`
This will call an ACPI method attempting to power down the Nvidia GPU.  Requires [acpi_call](https://github.com/mkottman/acpi_call), or `pacman -S acpi_call`.  This kernel module includes an associated script that will attempt to find the ACPI method for your GPU, which should be set in `acpi_method`. [Hybrid Graphics](https://wiki.archlinux.org/index.php/Hybrid_graphics) on the Arch wiki provides more information.

`acpi_call` is to ensure the acpi_call kernel module is loaded

`acpi_call_set` is a templated (ERB) file that will be copied to _/etc/tmpfiles.d_ to ensure the relevant ACPI method is called on boot

### `pci_removal`
A templated file usually copied to _/etc/tmpfiles.d_ that aims to remove the Nvidia PCI device.  Useful if you're finding commands such as `lspci` result in a system freeze

## `intel`
### `XOrg`
Intel XOrg configuration when in intel AND nvidia mode