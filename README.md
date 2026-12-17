# embinotec todo display made for esphome

[![CI](https://github.com/embinotec/embinotec-esphome-tododisplay/actions/workflows/ci.yml/badge.svg)](https://github.com/embinotec/embinotec-esphome-tododisplay/actions/workflows/ci.yml)
[![Made for ESPHome](https://img.shields.io/badge/Made%20for-ESPHome-blue?logo=esphome)](https://esphome.io/guides/made_for_esphome/)
[![ESPHome Version](https://img.shields.io/badge/ESPHome-%E2%89%A52026.8.0-green)](https://esphome.io/changelog/)
[![License](https://img.shields.io/github/license/embinotec/embinotec-esphome-tododisplay)](LICENSE.md)
[![GitHub Pages](https://img.shields.io/website?url=https%3A%2F%2Fembinotec.github.io%2Fembinotec-esphome-tododisplay%2F&label=GitHub%20Pages&up_message=online&down_message=offline)](https://embinotec.github.io/embinotec-esphome-tododisplay/)

![Made for ESPHome](https://esphome.io/images/made-for-esphome-black-on-white.svg)

Eink Display zur Anzeige von ToDo-Listen aus HomeAssistant.


## Hardware

**Hardware could be purchased at [embinotec.de](https://www.embinotec.de/produktseite/todo-display).**  
<!-- ![TodoDisplay](./assets/images/todo_display.jpeg "Display on fridge") -->

### Overview

![CallOuts](./assets/images/todo_display-callouts.png "Overview")

- [A] Display
- [B] Jog dial | up, down, push
- [C] Microphone / Status LED
- [D] USB-C connector
- [E] SD-Card slot
- [F] User button
- [G] Power button

## Install 

### esphome device

Besides the preconfigure device setup in section `Fallback wifi` you have two possibilities to setup your device in your own esphome instance.

1. Copy the tododisplay.yaml into your ´esphome/config/´ folder. OR
2. Setup a new device in your esphome builder and import the tododisplay.yaml as configuration. OR
3. Add a new plain ESP32s3 generic device in esphome build and add `dashboard_import: https://github.com/embinotec/embinotec-esphome-tododisplay/blob/master/esphome/tododisplay.yaml`

### Fallback wifi

Display will be deliverted preconfigured. Scan your wifi area for a device called todo_display. Connect to the wifi with password `embinotec`. Set your wifi credentials in the captive portal.

### Setting up the template in HomeAssistant

- Add folder `templates` in homeAssistant/config 
``` bash 
  mkdir templates
```
- Add the following line to your `configuration.yaml` to include all valid templates
  ``` yaml
  template: !include_dir_merge_list templates/
  ```
- Copy the {project}\HomeAssistant\template_todo.yaml into templates folder
- Do a full restart your HomeAssistant instance.
- Use the folloging encryption key `LYUHjGeXYpZ4oLd0ojovX1Qpmt+6K8a92LrnaHzEdQ8=`

- ATTENTION: Make sure that esphome device is able to be able to change the list. 

## Usage

### Wake up the device

To save power the device is in deepsleep for 13 minutes and wakes for 2 minutes to start wifi and pulls updates of the list.
To wake the device during deep sleep you could use the jog dial buttons as well as user button to wake the device from deep sleep. Please be patined and give the device some seconds to stare wake up routine, start wifi and update the dispaly. After display refreshes, you could use the devices in normal operation.

### Reset the device

Different from other esp devices the reset button is not directly connected to the reset pin of the esp. You will push and hold the reset button for at least 10 seconds to force a reset.

### The usual flow:  

1. Place the box in fridge.
2. Enter item and description in HomeAssistant todo list.
3. When box is removed from fridge, use jog dial [B] to navigate to item index of the box.
4. Press and hold jog dial [B] for minimum 3 seconds.
5. Popup screen confirms the remove of the index in list.