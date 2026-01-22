# Examples from the /smarthome/sensor endpoint

<!-- ## TEMPLATE
<details>

<summary>TEMPLATE</summary>

```
```

</details> -->

## Duux Edge Heater v2

<details>

<summary>EDGE V2</summary>

```
{
  "data": [
    {
      "id": 274364,
      "type": "51",
      "name": "DUUX.1.266641",
      "displayName": "Office Heater",
      "owner": "storage",
      "deviceId": "REDACTED",
      "sensorTypeId": 50,
      "online": true,
      "connectionUpdateDate": "2026-01-12T06:42:19.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.3.10",
        "alexaDisplayCategories": "[\"THERMOSTAT\"]",
        "name": "DUUX Edge heater v2",
        "description": "DUUX Edge heater v2",
        "googleDeviceType": "action.devices.types.HEATER",
        "id": 50,
        "type": 51,
        "Traits": [
          {
            "id": 1,
            "commands": [
              "tune set power {on}"
            ],
            "config": {
              "unique_name": "OnOff",
              "on": {
                "requestStatusPath": "latestData.fullData.power",
                "mapValue": {
                  "valueMap": [
                    {
                      "match": true,
                      "value": 1
                    },
                    {
                      "match": false,
                      "value": 0
                    }
                  ]
                }
              }
            },
            "name": "OnOff",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "friendlyNames": [
                {
                  "lang": "en",
                  "synonyms": [
                    "Power",
                    "Power Switch",
                    "On Off"
                  ]
                },
                {
                  "lang": "es",
                  "synonyms": [
                    "Encendido",
                    "Interruptor",
                    "Encender Apagar"
                  ]
                }
              ]
            }
          },
          {
            "id": 4,
            "commands": [
              "tune set sp {temperatureSetpoint}",
              "tune set mode {heaterMode}"
            ],
            "config": {
              "unique_name": "TemperatureSettingEdgeHeater",
              "temperatureSetpoint": {
                "requestStatusPath": "latestData.fullData.sp"
              },
              "temperature": {
                "requestStatusPath": "latestData.fullData.temp"
              },
              "heaterMode": {
                "defaultReturnValue": "HEAT"
              }
            },
            "name": "TemperatureSetting",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "temperatureStepCelsius": 1,
              "temperatureRange": {
                "minThresholdCelsius": 5,
                "maxThresholdCelsius": 36
              },
              "availableThermostatModes": [
                "HEAT"
              ]
            }
          },
          {
            "id": 16,
            "commands": [
              "tune set night {nightMode}"
            ],
            "config": {
              "unique_name": "NightMode",
              "availableMode": {
                "defaultReturnName": "night_mode",
                "defaultReturnSetting": "off",
                "requestStatusPath": "latestData.fullData.night"
              },
              "command_key": "nightMode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "night_mode",
                  "command_key": "nightMode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Night mode",
                        "Sleep mode",
                        "Quiet mode"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo noche"
                      ],
                      "lang": "es"
                    }
                  ],
                  "settings": [
                    {
                      "setting_name": "off",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Off"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Off"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "on",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "On"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "On"
                          ],
                          "lang": "es"
                        }
                      ]
                    }
                  ],
                  "ordered": true
                }
              ]
            }
          },
          {
            "id": 18,
            "commands": [
              "tune set heating {mode}"
            ],
            "config": {
              "unique_name": "EdgeOilModesTrait",
              "availableMode": {
                "defaultReturnName": "edge_mode",
                "defaultReturnSetting": "low",
                "requestStatusPath": "latestData.fullData.heatin"
              },
              "command_key": "mode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "edge_mode",
                  "command_key": "mode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Mode",
                        "Setting",
                        "Program",
                        "Profile"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo"
                      ],
                      "lang": "es"
                    }
                  ],
                  "settings": [
                    {
                      "setting_name": "low",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Low"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Baja"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "high",
                      "setting_value": "2",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "High"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Alta"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "max",
                      "setting_value": "3",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Boost",
                            "Max"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Aumento"
                          ],
                          "lang": "es"
                        }
                      ]
                    }
                  ],
                  "ordered": true
                }
              ]
            }
          }
        ]
      },
      "space": {
        "name": "Office"
      },
      "latestData": {
        "deviceId": "REDACTED",
        "pluginName": "tune",
        "pluginUid": "ml6gqdjaacijzzgq",
        "data": {
          "temp": 15,
          "hum": null,
          "tvoc": null,
          "co2": null,
          "pmn03": null,
          "pmn05": null,
          "pm1": null,
          "pm2_5": null,
          "pm0_3": null,
          "pm0_5": null,
          "pm10": null,
          "time": "2026-01-12T19:24:05Z",
          "sensor": "REDACTED",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "ml6gqdjaacijzzgq"
        },
        "fullData": {
          "1": null,
          "2": null,
          "3": null,
          "4": null,
          "5": null,
          "6": null,
          "7": null,
          "8": null,
          "9": null,
          "10": null,
          "11": null,
          "12": null,
          "13": null,
          "14": null,
          "15": null,
          "16": null,
          "18": null,
          "19": null,
          "20": null,
          "21": null,
          "22": null,
          "24": null,
          "101": null,
          "103": null,
          "time": "2026-01-12T19:24:05Z",
          "aq": null,
          "basel": null,
          "batcha": null,
          "batlvl": null,
          "blow": null,
          "co2": null,
          "di1": null,
          "di2": null,
          "di3": null,
          "dp1": null,
          "dp2": null,
          "dp3": null,
          "dpr": null,
          "dpt": null,
          "dry": null,
          "eco": null,
          "eco2": null,
          "err": 0,
          "fan": null,
          "filres": null,
          "filter": null,
          "heatin": 3,
          "horosc": null,
          "hours": null,
          "hum": null,
          "ion": null,
          "laundr": null,
          "led": null,
          "lock": 0,
          "mode": 0,
          "night": 0,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "ml6gqdjaacijzzgq",
          "pm1": null,
          "pm10": null,
          "pm2_5": null,
          "pmn03": null,
          "pmn05": null,
          "pmn1": null,
          "pmn10": null,
          "pmn25": null,
          "pmn5": null,
          "power": 1,
          "ppm": null,
          "pump": null,
          "raw": null,
          "sensor": "REDACTED",
          "sleep": null,
          "source": "Ingestor1",
          "sp": 16,
          "speed": null,
          "status": 0,
          "swing": null,
          "t1": null,
          "t10": null,
          "t2": null,
          "t3": null,
          "t4": null,
          "t5": null,
          "t6": null,
          "t7": null,
          "t8": null,
          "t9": null,
          "temp": 15,
          "tilt": null,
          "timer": 0,
          "timerr": null,
          "timrm": 0,
          "tvoc": null,
          "unit": null,
          "verosc": null,
          "wm": null,
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pm0_3": null,
          "pm0_5": null
        },
        "scores": null,
        "labels": null,
        "latest": "2026-01-12T19:24:05"
      }
    }
  ],
  "errorMessage": null
}
```

</details>

## DUUX Threesixty 2023
<details>

<summary>Threesixty 2023</summary>

```
{
  "data": [
    {
      "id": 168313,
      "type": "50",
      "name": "DUUX.1.160603",
      "displayName": null,
      "owner": "storage",
      "deviceId": "08:d1:f9:a4:2c:d8",
      "sensorTypeId": 49,
      "online": true,
      "connectionUpdateDate": "2025-10-29T10:40:37.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.3.10",
        "alexaDisplayCategories": "[\"THERMOSTAT\"]",
        "name": "DUUX Threesixty 2023",
        "description": "Threesixty 2023 heater",
        "googleDeviceType": "action.devices.types.THERMOSTAT",
        "id": 49,
        "type": 50,
        "Traits": [
          {
            "id": 1,
            "commands": [
              "tune set power {on}"
            ],
            "config": {
              "unique_name": "OnOff",
              "on": {
                "requestStatusPath": "latestData.fullData.power",
                "mapValue": {
                  "valueMap": [
                    {
                      "match": true,
                      "value": 1
                    },
                    {
                      "match": false,
                      "value": 0
                    }
                  ]
                }
              }
            },
            "name": "OnOff",
            "queryOnly": 0,
            "type": "command",
            "settings": null
          },
          {
            "id": 2,
            "commands": [
              "tune set sp {temperatureSetpoint}",
              "tune set mode {heaterMode}"
            ],
            "config": {
              "unique_name": "TemperatureSetting",
              "temperatureSetpoint": {
                "requestStatusPath": "latestData.fullData.sp"
              },
              "temperature": {
                "requestStatusPath": "latestData.fullData.temp"
              },
              "heaterMode": {
                "defaultReturnValue": "HEAT"
              }
            },
            "name": "TemperatureSetting",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "temperatureStepCelsius": 1,
              "thermostatTemperatureRange": {
                "minThresholdCelsius": 18,
                "maxThresholdCelsius": 30
              },
              "availableThermostatModes": [
                "OFF",
                "HEAT",
                "ON"
              ]
            }
          },
          {
            "id": 9,
            "commands": [
              "tune set mode {mode}"
            ],
            "config": {
              "unique_name": "TempModesTrait",
              "availableMode": {
                "defaultReturnName": "temp_mode",
                "defaultReturnSetting": "low",
                "requestStatusPath": "latestData.fullData.mode"
              },
              "command_key": "mode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "temp_mode",
                  "command_key": "mode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Temperature Mode",
                        "Temp Mode"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo Temperatura",
                        "Temperatura"
                      ],
                      "lang": "es"
                    }
                  ],
                  "settings": [
                    {
                      "setting_name": "high",
                      "setting_value": "2",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "High"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Alta"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "mid",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Mid"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Media"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "low",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Low"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Baja"
                          ],
                          "lang": "es"
                        }
                      ]
                    }
                  ],
                  "ordered": true
                }
              ]
            }
          }
        ]
      },
      "space": {
        "name": null
      },
      "latestData": {
        "deviceId": null,
        "pluginName": null,
        "pluginUid": null,
        "data": null,
        "fullData": null,
        "scores": null,
        "labels": null,
        "latest": "0001-01-01T00:00:00"
      }
    }
  ],
  "errorMessage": null
}

```

</details>

## DUUX Beam Mini
<details>

<summary>Beam Mini</summary>

```
    {
      "id": 39384,
      "type": "25",
      "name": "DUUX.1.33998",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 35,
      "online": true,
      "connectionUpdateDate": "2026-01-20T05:24:05.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.3.10",
        "alexaDisplayCategories": "[\"OTHER\"]",
        "name": "DUUX Beam Mini",
        "description": "Beam Mini 3L humidifier",
        "googleDeviceType": "action.devices.types.HUMIDIFIER",
        "id": 35,
        "type": 25,
        "Traits": [
          {
            "id": 1,
            "commands": [
              "tune set power {on}"
            ],
            "config": {
              "unique_name": "OnOff",
              "on": {
                "requestStatusPath": "latestData.fullData.power",
                "mapValue": {
                  "valueMap": [
                    {
                      "match": true,
                      "value": 1
                    },
                    {
                      "match": false,
                      "value": 0
                    }
                  ]
                }
              }
            },
            "name": "OnOff",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "friendlyNames": [
                {
                  "lang": "en",
                  "synonyms": [
                    "Power",
                    "Power Switch",
                    "On Off"
                  ]
                },
                {
                  "lang": "es",
                  "synonyms": [
                    "Encendido",
                    "Interruptor",
                    "Encender Apagar"
                  ]
                }
              ]
            }
          },
          {
            "id": 3,
            "commands": [
              "tune set sp {humiditySetpoint}"
            ],
            "config": {
              "unique_name": "HumiditySetting",
              "humiditySetpoint": {
                "requestStatusPath": "latestData.fullData.sp"
              },
              "humidity": {
                "requestStatusPath": "latestData.fullData.hum"
              }
            },
            "name": "HumiditySetting",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "precision": 1,
              "humiditySetpointRange": {
                "minPercent": 20,
                "maxPercent": 80
              }
            }
          }
        ]
      },
      "space": {
        "name": null
      },
      "latestData": {
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "a6gwkcz1yvatuyxq",
        "data": {
          "temp": 14,
          "hum": 53,
          "tvoc": null,
          "co2": null,
          "pmn03": null,
          "pmn05": null,
          "pm1": null,
          "pm2_5": null,
          "pm0_3": null,
          "pm0_5": null,
          "pm10": null,
          "time": "2026-01-21T15:14:43Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "a6gwkcz1yvatuyxq"
        },
        "fullData": {
          "time": "2026-01-21T15:14:43Z",
          "1": null,
          "10": null,
          "101": null,
          "103": null,
          "11": null,
          "12": null,
          "13": null,
          "14": null,
          "15": null,
          "16": null,
          "18": null,
          "19": null,
          "2": null,
          "20": null,
          "21": null,
          "22": null,
          "24": null,
          "3": null,
          "4": null,
          "5": null,
          "6": null,
          "7": null,
          "9": null,
          "aq": null,
          "basel": null,
          "batcha": null,
          "batlvl": null,
          "blow": null,
          "co2": null,
          "di1": null,
          "di2": null,
          "di3": null,
          "dp1": null,
          "dp2": null,
          "dp3": null,
          "dpr": null,
          "dpt": null,
          "dry": null,
          "eco": null,
          "eco2": null,
          "err": 0,
          "fan": null,
          "filres": null,
          "filter": null,
          "heatin": null,
          "horosc": null,
          "hours": null,
          "hum": 53,
          "ion": null,
          "laundr": null,
          "led": null,
          "lock": null,
          "mode": 1,
          "night": null,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "a6gwkcz1yvatuyxq",
          "pm1": null,
          "pm10": null,
          "pm2_5": null,
          "pmn03": null,
          "pmn05": null,
          "pmn1": null,
          "pmn10": null,
          "pmn25": null,
          "pmn5": null,
          "power": 1,
          "ppm": null,
          "pump": null,
          "raw": null,
          "sensor": "**REDACTED**",
          "sleep": null,
          "source": "Ingestor1",
          "sp": 51,
          "speed": 1,
          "status": null,
          "swing": null,
          "t1": null,
          "t10": null,
          "t2": null,
          "t3": null,
          "t4": null,
          "t5": null,
          "t6": null,
          "t7": null,
          "t8": null,
          "t9": null,
          "temp": 14,
          "tilt": null,
          "timer": 0,
          "timerr": null,
          "timrm": null,
          "tvoc": null,
          "unit": null,
          "verosc": null,
          "wm": null,
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pm0_3": null,
          "pm0_5": null
        },
        "scores": null,
        "labels": null,
        "latest": "2026-01-21T15:14:43"
      }
    }
  ]
```

</details>