# Custom method `TheFelix93.rb` and Windows GUI

Written by [TheFelix93](https://github.com/TheFelix93/ets-to-homeassistant), contributed to [ets-to-homeassistant](../README.md).

Now also password protected ETS projects (ETS5 + ETS6) are supported! The CMD will prompt for it

In theory ETS6 projects are fully supported, but I only test a small project with one light

Now with GUI and prebuilt .exe files to enable usage without Ruby dev-env on Windows

Important: All files and the folder structure is needed so just download `ets-to-homeassistant-windows.zip` from the [latest release](https://github.com/laurent-martin/ets-to-homeassistant/releases/latest) and extract it where you want.
Exe files can be found in `/bin` of this archive: they are not part of the Ruby gem.
They are not signed: Windows may show a warning at the first start.
If you want to execute the command via the GUI you need to run `EtsToHassTheFelix93GUI.exe`.
The exe files must stay in the bin folder for relative pathing.
![ETS to Homeassistant GUI ](../images/TheFelix93/EtsToHassTheFelix93GUI.jpg)

* Currently, used/implemented ETS-functions:
  * `switchable_light`
    * On/Off
  * `dimmable_light`
    * Dimmable
    * RGB
    * CCT/tunable white
  * `sun_protection`
    * standard covers
    * shutters with angle-settings
  * `custom`
    * binary sensors (e.g. reed contacts, presence or any true/false GA),
    * All types of sensors (DPT-to-HA-Sensor-Type mapping table from documentation is used see <https://www.home-assistant.io/integrations/knx/#value-types>),
    * switches
    * [NEW] climate
    * [NEW] Number new domain number (<https://www.home-assistant.io/integrations/knx/#number>). Optional: Specific settings like min, max, step can be set manually in YAML output, because there are to many usecases.
  * [NEW] Deactivated functions, to skip ETS functions that might exist because of other reasons (I am open for improvements for your usecases, if you want to skip a function without changing the function name its technically possible, but was not relevant for my usecases.)

This script uses ETS-Function-name-patterns to identify the function types and middle-group or any GA-Pattern to map GAs to HA specific attributes.
These patterns can be configured to your needs. Any pattern must be unique in its own context.

## Who can use

* KNX integrators and end-users with access to the ETS project and knowledge about using ETS.
* Small to no knowledge of programming to change the script settings
* Small knowledge of command line usage, to run the script and read the output log.
* Ruby development environment (not needed with the `.exe` files)
* Just read the how-to!

## How to use

1. Follow the [installation instructions](../README.md#installation).
   To run the GUI from its source on Windows (`bin/EtsToHassTheFelix93GUI.rbw`), install its gems in the folder of the repository: `bundle install --with gui`
2. Make sure all devices that you want in HA are available as ETS functions in your ETS project. See [ETS functions project requirements/recommendations](#ets-functions-project-requirementsrecommendations)
3. Adapt script settings to your ETS project see [Settings inside `TheFelix93.rb`](#settings-inside-thefelix93rb)
4. Execute main script

   Adapt the paths in the command to your environment. I recommend using absolute paths. It's less error-prone:

   ```bash
   ets_to_hass --format homeass --full-name --fix YOUR_SCRIPT_PATH\lib\ets_to_hass\specific\TheFelix93.rb --output YOUR_OUTPUT_PATH\config_knx.yaml YOUR_ETS_PROJECT_PATH\myexport.knxproj
   ```

5. Check the output to identify misconfigurations in your ETS project and functions.
   All warnings from my custom method start with "TheFelix93" e.g. `WARN -- : TheFelix93 Ankleide FB Heizung function type heating_floor not implemented.`
6. Import output YAML into home assistant. Enjoy.

## Possible output YAML

[examples/TheFelix93_result.yaml](../examples/TheFelix93_result.yaml)

## ETS functions project requirements/recommendations

* Every GA that you want to get in KNX yaml config must be grouped into ETS-Functions. (Nobody can guess which GAs belong together. ETS Functions are used to create relations between GAs, that are very similar to HA entities.)
* All GAs must be tagged with the correct DPT, see [DPT to HA attribute type mapping](#mapping-ga-dpt-to-home-assistant-entity-attribute-type)
* The script requires unique text patterns in function names, so create your ETS function structure accordingly.
* The script requires unique GA-patterns to correctly map all sorts of HA-KNX attributes. I use **function/sub-function/channel-name** and script settings are set accordingly. Other schemes work as well, you just need to change the script settings to fit your system.
* A building structure in ETS project is recommended. It makes it easy to identify HA entities later. I like to have function name, room and floor as part of the entity name.

Examples from my ETS project:

* ETS building structure and ETS example room

   ![ETS building structure](../images/TheFelix93/ETS%20building%20structure.jpg)
   ![ETS example room](../images/TheFelix93/ETS%20example%20room.jpg)

* Deactivated ETS function (use it to let the script ignore the ETS function)

   ![ETS example deactivated](../images/TheFelix93/ETS%20function%20deactivated.jpg)
  
* ETS function CCT light
  
   ![ETS function CCT light](../images/TheFelix93/ETS%20function%20CCT%20light.jpg)
* ETS function RGB light
  
![ETS function RGB light](../images/TheFelix93/ETS%20function%20RBG%20light.jpg)

* ETS function dimmable light

![ETS function dimmable light](../images/TheFelix93/ETS%20function%20dimmable%20light.jpg)

* ETS function sensor current
* basically every sensor type works because the DPT from ETS is used to determine the HA sensor_type
  
![ETS function sensor current](../images/TheFelix93/ETS%20function%20sensor%20current.jpg)

* ETS function sensor temperature
  
![ETS function sensor temperature](../images/TheFelix93/ETS%20function%20sensor%20temperature.jpg)

* ETS function shutter
  
![ETS function shutter](../images/TheFelix93/ETS%20function%20shutter.jpg)

* ETS function standard cover
  
![ETS function standard cover](../images/TheFelix93/ETS%20function%20standard%20cover.jpg)

* ETS function switch
  
![ETS function switch](../images/TheFelix93/ETS%20function%20switch.jpg)

* ETS function switchable light
  
![ETS function switchable light](../images/TheFelix93/ETS%20function%20switchable%20light.jpg)

* ETS function climate

![ETS function climate](../images/TheFelix93/ETS%20function%20climate.jpg)

* ETS function numeric value: no screenshot available

```yaml
number:
- name: Input Lüftungsvoreinstellung Lüftung Zentral
  type: pulse
  address: 24/1/2
  state_address: 24/1/1
```

## Settings inside `TheFelix93.rb`

`TheFelix93.rb` starts with a settings section.

All patterns are case-in-sensitive.

```ruby
#### GENERAL ####
ENTITY_NAME_WITH_FLOOR = true # if true and a function lies below a floor, the floor name is appended to the HA entity name

SKIP_PATTERN = 'deactivated'


CLIMATE_TEMP_STEP = 0.5 # Defines the step size in Kelvin for each step of setpoint_shift (scale factor). For non setpoint-shift configurations this is used to set the step of temperature sliders in UI.
CLIMATE_SHIFT_POINT_MODE = 'DPT9002'

SENSOR_SYNC_STATE = true # can be used to change default sync state setting for binary sensors, see HA KNX docu.

#### Lights #####
# DPT 7.600 in Lights can be 'color_temperature_state_address' or 'color_temperature_address', thus we need a criteria to decide.
# In my ETS project I have a GAs with middle groups that are unique for each function
GA_MIDDLE_GROUP_PATTERN_BRIGHTNESS_SET = '/3/'
GA_MIDDLE_GROUP_PATTERN_BRIGHTNESS_STATUS = '/6/'

## CCT ##
GA_MIDDLE_GROUP_PATTERN_COLOR_TEMP_SET = '/5/'
GA_MIDDLE_GROUP_PATTERN_COLOR_TEMP_STATUS = '/7/'

## RGB ##
GA_MIDDLE_GROUP_PATTERN_RGBCOLOR_SET = '/7/'
GA_MIDDLE_GROUP_PATTERN_RGBCOLOR_STATUS = '/5/'

#### Covers ####
GA_MIDDLE_GROUP_PATTERN_COVER_UP_DOWN = '/0/' # To enable up/down arrows in HA. I have to put my middle group here to distinguish between up/down and current-direction GA. Both have the same DPT.
GA_MIDDLE_GROUP_PATTERN_COVER_POSITION_STATUS = '/4/'
GA_MIDDLE_GROUP_PATTERN_COVER_POSITION_SET = '/3/'
GA_MIDDLE_GROUP_PATTERN_COVER_ANGLE_SET = '/5/'
GA_MIDDLE_GROUP_PATTERN_COVER_ANGLE_STATUS = '/6/'

### Climate ###
GA_MIDDLE_GROUP_PATTERN_CURRENT_TEMP = '/0/'
GA_MIDDLE_GROUP_PATTERN_TARGET_TEMP = '/1/'
GA_MIDDLE_GROUP_PATTERN_OPERATION_MODE_SET = '/5/'
GA_MIDDLE_GROUP_PATTERN_OPERATION_MODE_STATUS = '/6/'


#### Sensors ####
#I name all my sensors like "*Sensor*" in :custom ets functions. This name pattern is used by the script to distinguish them from other custom functions.
#string must be part of ets function name
PATTERN_SENSOR = 'sensor'

## patterns to map HA device classes tell HA the type of binary sensor
#string must be part of ets function name
PATTERN_PRESENCE_SENSOR = 'präsenz'
PATTERN_WINDOW_CONTACT = 'fensterkontakt'
PATTERN_WINDALARM_SENSOR = 'windalarm'


#### Switches ####
# If non of the sensor patterns matched then the custom function must be a switch.
#string must be part of ets function name
PATTERN_SWITCH = nil # if you define a switch pattern, then only matches are added as switches to output YAML. With nil set, all remaining custom functions are considered as switches.
```

## Mapping GA DPT to home assistant entity attribute type

DPS that are listed multiple times are distinguished by other criteria e.g. ETS-function type or pattern in name, middle group pattern defined in settings above.

DPT                            |  attribute_name
-------------------------------|----------------------------------
1.001, 1.010                   |  address
1.011                          |  state_address
7.600                          |  color_temperature_state_address
7.600                          |  color_temperature_address
5.001                          |  brightness_state_address
5.001                          |  brightness_address
232.600                        |  color_address
232.600                        |  color_state_address
1.008                          |  move_long_address
1.007, 1.017                   |  stop_address
5.001                          |  position_state_address
5.001                          |  position_address
5.001                          |  angle_address
5.001                          |  angle_state_address
1.007, 6.010, 9.002            |  setpoint_shift_address
9.002                          |  setpoint_shift_state_address
9.001                          |  temperature_address
9.001                          |  target_temperature_state_address
20.102                         |  operation_mode_address
20.102                         |  operation_mode_state_address
5.001                          |  command_value_state_address
any DPT for sensor based [KNX HA docu](https://www.home-assistant.io/integrations/knx/#value-types)  |  state_address
