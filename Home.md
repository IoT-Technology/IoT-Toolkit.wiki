<h2 align="center">
    <a href="https://github.com/IoT-Technology/IoT-Toolkit/wiki" target="blank_">
        <img height="250" alt="ToolKit" src="https://user-images.githubusercontent.com/23117382/237898570-74c2ddc8-46cd-49d5-9c31-fa0018e0fb5d.png"/>
    </a>
    <br>
    ToolKit: human-friendly IoT Protocol client CLI🔧
</h2>


**Toolkit** is a client-side command line tool that supports multiple iot protocols.

 CoAP, MQTT and NB-IoT(China Telecom AEP platform, China Mobile OneNET platform) protocols are currently supported, and more protocols will be supported in the future. 
 
 Toolkit provides a modern design, automatic completion, multi-language configuration, good user interaction, and easy operation. 
 
 It runs on Linux, Unix, Windows and Raspberry Pi, does not depend on any runtime.

---

## Main features

<table style="text-align:center">
  <tr>
    <td width='33%'>
     <h4>&#127932; Integrate multi IoT protocols</h4>
      <p>Support MQTT, CoAP and NB-IoT protocols, more protocols will be supported in the future, more detailed protocol printing information;</p>
    </td>
    <td width='33%'>
     <h4>&#128064; Multiple operating support</h4>
      Runs on Linux, Unix, Windows and Raspberry Pi
    </td>
    <td width='33%'>
      <h4>&#127759; International</h4>
      Multi-language configuration, Chinese、English、French and German support;
    </td>
  </tr>
  <tr>
    <td width='33%'>
      <h4>&#128147; ANSI Colors and Styles Help</h4>
       Colors make command output look good, contrast important elements with the rest, and reduce user cognitive load;
    </td>
    <td width='33%'>
      <h4>&#128101; Modern Design</h4>
      Provides Auto-Completion, user interaction is good and easy to operate;
    </td>
    <td width='33%'>
      <h4>&#128175; Low memory usage and faster startup speed</h4>
      Static compilation runs avoid the CPU overhead of the JIT. using Native Image provides faster VM performance and startup speed. No need to rely on any running environment.
    </td>
  </tr>
</table>


## Usage

To install Toolkit CLI on your system please follow the Installation instructions.

The easiest way to start the CLI is by typing: $ toolkit See also $ toolkit --help.

With this you get an output on how to use Toolkit CLI:

```bash
A handy toolkit for IoT developers and learners.
usage: toolkit [--version] [--help] <command> [<args>]

These are common Toolkit commands in a variety of contexts:

Toolkit general configuration operation (reference:toolkit config -h)
locale         language configuration support zh=chinese; de=german; en=english; fr=french

user-friendly CoAP protocol client toolkit (reference:toolkit coap -h)
disc:           list available resources
get:            Request data from CoAP Resource
post:           Create/Update data in CoAP Resource
put:            Update data in CoAP Resource
delete:         Delete CoAP Resource

user-friendly MQTT protocol client toolkit (reference:toolkit mqtt -h)
publish:        publish a message to the broker
subscribe:      subscribe for updates from the broker

look at `toolkit <command> --help`, to ge help for a given subcommand or concept.

```

## Synopsis

```bash
toolkit [subCommand] [OPTION] [OPTION]
```

## Supported Protocols at start

- MQTT

- CoAP


## Basic MQTT usages

[![asciicast](https://asciinema.org/a/585759.svg)](https://asciinema.org/a/585759)

```bash
toolkit mqtt pub
```
This command:

- connects an mqtt client to a broker located on host(for example: test.mosquitto.org) and port(1883),

- publishes a message to a defined topic




## Basic CoAP usages

[![asciicast](https://asciinema.org/a/585753.svg)](https://asciinema.org/a/585753)

```bash
toolkit coap get coap://coap.me/test
```
This command:

- obtain the information from  `coap://coap.me/test`
