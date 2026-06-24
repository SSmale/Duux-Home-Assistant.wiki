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

## DUUX Neo
<details>

<summary>Neo</summary>

```
{
  "data": [
    {
      "id": 86641,
      "type": "32",
      "name": "DUUX.1.79185",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 47,
      "online": true,
      "connectionUpdateDate": "2026-04-06T05:31:15.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.3.10",
        "alexaDisplayCategories": "[\"AIR_PURIFIER\"]",
        "name": "DUUX Neo",
        "description": "DUUX Neo humidifier",
        "googleDeviceType": "action.devices.types.HUMIDIFIER",
        "id": 47,
        "type": 32,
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
                      "setting_name": "normal",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal",
                            "Day",
                            "Off"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Off",
                            "Quita"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "night",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Night",
                            "Sleep",
                            "On"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "On",
                            "Enciende"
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
            "id": 17,
            "commands": [
              "tune set speed {mode}"
            ],
            "config": {
              "unique_name": "SprayVolumeModesTrait",
              "availableMode": {
                "defaultReturnName": "spray_mode",
                "defaultReturnSetting": "low",
                "requestStatusPath": "latestData.fullData.speed"
              },
              "command_key": "mode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "spray_mode",
                  "command_key": "mode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Spray Mode",
                        "Spray",
                        "Spray Volume",
                        "Mist Output",
                        "Output Level"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo pulverización",
                        "Pulverización"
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
          },
          {
            "id": 25,
            "commands": [
              "tune set mode {mode}"
            ],
            "config": {
              "unique_name": "HumModesTraitNeo",
              "availableMode": {
                "defaultReturnName": "hum_mode_neo",
                "defaultReturnSetting": "auto",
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
                  "name": "hum_mode_neo",
                  "command_key": "mode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Humidity Mode",
                        "Hum Mode",
                        "Setting",
                        "Program",
                        "Profile"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo Humedad",
                        "Humedad"
                      ],
                      "lang": "es"
                    }
                  ],
                  "settings": [
                    {
                      "setting_name": "auto",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Auto"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Automático"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "normal",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Normal"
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
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "7uwnkumoart5krjo",
        "data": {
          "temp": null,
          "hum": 30,
          "tvoc": null,
          "co2": null,
          "pmn03": null,
          "pmn05": null,
          "pm1": null,
          "pm2_5": null,
          "pm0_3": null,
          "pm0_5": null,
          "pm10": null,
          "time": "2026-04-21T10:15:48Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "7uwnkumoart5krjo"
        },
        "fullData": {
          "time": "2026-04-21T10:15:48Z",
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
          "8": null,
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
          "hum": 30,
          "ion": null,
          "laundr": null,
          "led": null,
          "lock": null,
          "mode": 0,
          "night": 0,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "7uwnkumoart5krjo",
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
          "sp": 45,
          "speed": 2,
          "status": null,
          "status_valve": null,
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
          "temp": null,
          "tilt": null,
          "timer": 0,
          "timerr": null,
          "timrm": 0,
          "tirem": null,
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
        "latest": "2026-04-21T10:15:48"
      }
    }
  ],
  "errorMessage": null
}
```

</details>

## DUUX Bright 2
<details>

<summary>Bright 2</summary>

```
{
  "data": [
    {
      "id": 336411,
      "type": "55",
      "name": "DUUX.1.325503",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 61,
      "online": true,
      "connectionUpdateDate": "2026-03-31T09:41:56.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.3.9",
        "alexaDisplayCategories": "[\"AIR_PURIFIER\"]",
        "name": "DUUX Bright 2",
        "description": "Duux Bright air filter",
        "googleDeviceType": "action.devices.types.AIRPURIFIER",
        "id": 61,
        "type": 55,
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
            "id": 15,
            "commands": [
              "tune set speed {mode}"
            ],
            "config": {
              "unique_name": "FiveModesTrait",
              "availableMode": {
                "defaultReturnName": "five_mode",
                "defaultReturnSetting": "auto",
                "requestStatusPath": "latestData.fullData.speed"
              },
              "command_key": "mode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "five_mode",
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
                      "setting_name": "auto",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Auto"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Auto"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "one",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "One"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Una"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "two",
                      "setting_value": "2",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Two"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Dos"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "three",
                      "setting_value": "3",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Three"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "tres"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "four",
                      "setting_value": "4",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Four"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Cuatro"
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
                      "setting_name": "normal",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal",
                            "Day",
                            "Off"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Off",
                            "Quita"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "night",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Night",
                            "Sleep",
                            "On"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "On",
                            "Enciende"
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
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "k5vp5egivfb0wndm",
        "data": {
          "temp": null,
          "hum": null,
          "tvoc": 0,
          "co2": null,
          "pmn03": null,
          "pmn05": null,
          "pm1": null,
          "pm2_5": null,
          "pm0_3": null,
          "pm0_5": null,
          "pm10": null,
          "time": "2026-04-01T15:32:27Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "k5vp5egivfb0wndm"
        },
        "fullData": {
          "time": "2026-04-01T15:32:27Z",
          "1": null,
          "10": null,
          "101": null,
          "103": null,
          "11": null,
          "12": null,
          "13": null,
          "14": null,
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
          "aq": 0,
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
          "err": null,
          "fan": null,
          "filres": 0,
          "filter": 100,
          "heatin": null,
          "horosc": null,
          "hours": null,
          "hum": null,
          "ion": 1,
          "laundr": null,
          "led": null,
          "lock": null,
          "mode": null,
          "night": 0,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "k5vp5egivfb0wndm",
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
          "ppm": 17,
          "pump": null,
          "raw": null,
          "sensor": "**REDACTED**",
          "sleep": null,
          "source": "Ingestor1",
          "sp": null,
          "speed": 3,
          "status": null,
          "status_valve": null,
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
          "temp": null,
          "tilt": null,
          "timer": 0,
          "timerr": 0,
          "timrm": null,
          "tvoc": 0,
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
        "latest": "2026-04-01T15:32:27"
      }
    }
  ],
  "errorMessage": null
}
```

</details>

## DUUX North
<details>

<summary>North</summary>

```
{
  "data": [
    {
      "id": 387663,
      "type": "28",
      "name": "DUUX.1.366579",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 42,
      "online": true,
      "connectionUpdateDate": null,
      "connectionType": "",
      "sensorType": {
        "fwVersion": "14.3.10",
        "alexaDisplayCategories": "[\"AIR_CONDITIONER\"]",
        "name": "DUUX North",
        "description": "DUUX North (no heater)",
        "googleDeviceType": null,
        "id": 42,
        "type": 28,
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
          }
        ]
      },
      "space": {
        "name": null
      },
      "latestData": {
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "84fkupiburdlhqbg",
        "data": {
          "temp": 21,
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
          "time": "2026-06-21T11:35:28Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "84fkupiburdlhqbg"
        },
        "fullData": {
          "time": "2026-06-21T11:35:28Z",
          "0": null,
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
          "8": null,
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
          "fan": 3,
          "filres": null,
          "filter": null,
          "heatin": null,
          "horosc": null,
          "hours": null,
          "hum": null,
          "ion": null,
          "laundr": null,
          "led": null,
          "lock": null,
          "mode": 1,
          "night": 0,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "84fkupiburdlhqbg",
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
          "sp": 16,
          "speed": null,
          "status": null,
          "status_valve": null,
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
          "temp": 21,
          "tilt": 0,
          "timer": 0,
          "timerr": null,
          "timrm": null,
          "tvoc": null,
          "unit": 0,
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
        "latest": "2026-06-21T11:35:28"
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

## DUUX Whisper Flex 2
<details>

<summary>Whisper Flex 2</summary>

```
{
  "data": [
    {
      "id": 354136,
      "type": "58",
      "name": "DUUX.1.342086",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 67,
      "online": true,
      "connectionUpdateDate": "2026-06-16T07:15:48.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.4.2",
        "alexaDisplayCategories": "[\"FAN\"]",
        "name": "DUUX Whisper Flex 2",
        "description": "DUUX Whisper Flex 2",
        "googleDeviceType": "action.devices.types.FAN",
        "id": 67,
        "type": 58,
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
            "id": 12,
            "commands": [
              "tune set speed {fanSpeed}"
            ],
            "config": {
              "unique_name": "FanSpeedSetting30Trait",
              "currentFanSpeedSetting": {
                "requestStatusPath": "latestData.fullData.speed"
              }
            },
            "name": "FanSpeed",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableFanSpeeds": {
                "speeds": [
                  {"speed_name": "1", "speed_values": [{"speed_synonym": ["One"], "lang": "en"}]},
                  {"speed_name": "2", "speed_values": [{"speed_synonym": ["Two"], "lang": "en"}]},
                  {"speed_name": "3", "speed_values": [{"speed_synonym": ["Three"], "lang": "en"}]},
                  {"speed_name": "4", "speed_values": [{"speed_synonym": ["Four"], "lang": "en"}]},
                  {"speed_name": "5", "speed_values": [{"speed_synonym": ["Five"], "lang": "en"}]},
                  {"speed_name": "6", "speed_values": [{"speed_synonym": ["Six"], "lang": "en"}]},
                  {"speed_name": "7", "speed_values": [{"speed_synonym": ["Seven"], "lang": "en"}]},
                  {"speed_name": "8", "speed_values": [{"speed_synonym": ["Eight"], "lang": "en"}]},
                  {"speed_name": "9", "speed_values": [{"speed_synonym": ["Nine"], "lang": "en"}]},
                  {"speed_name": "10", "speed_values": [{"speed_synonym": ["Ten"], "lang": "en"}]},
                  {"speed_name": "11", "speed_values": [{"speed_synonym": ["Eleven"], "lang": "en"}]},
                  {"speed_name": "12", "speed_values": [{"speed_synonym": ["Twelve"], "lang": "en"}]},
                  {"speed_name": "13", "speed_values": [{"speed_synonym": ["Thirteen"], "lang": "en"}]},
                  {"speed_name": "14", "speed_values": [{"speed_synonym": ["Fourteen"], "lang": "en"}]},
                  {"speed_name": "15", "speed_values": [{"speed_synonym": ["Fifteen"], "lang": "en"}]},
                  {"speed_name": "16", "speed_values": [{"speed_synonym": ["Sixteen"], "lang": "en"}]},
                  {"speed_name": "17", "speed_values": [{"speed_synonym": ["Seventeen"], "lang": "en"}]},
                  {"speed_name": "18", "speed_values": [{"speed_synonym": ["Eighteen"], "lang": "en"}]},
                  {"speed_name": "19", "speed_values": [{"speed_synonym": ["Nineteen"], "lang": "en"}]},
                  {"speed_name": "20", "speed_values": [{"speed_synonym": ["Twenty"], "lang": "en"}]},
                  {"speed_name": "21", "speed_values": [{"speed_synonym": ["Twenty-one"], "lang": "en"}]},
                  {"speed_name": "22", "speed_values": [{"speed_synonym": ["Twenty-two"], "lang": "en"}]},
                  {"speed_name": "23", "speed_values": [{"speed_synonym": ["Twenty-three"], "lang": "en"}]},
                  {"speed_name": "24", "speed_values": [{"speed_synonym": ["Twenty-four"], "lang": "en"}]},
                  {"speed_name": "25", "speed_values": [{"speed_synonym": ["Twenty-five"], "lang": "en"}]},
                  {"speed_name": "26", "speed_values": [{"speed_synonym": ["Twenty-six"], "lang": "en"}]},
                  {"speed_name": "27", "speed_values": [{"speed_synonym": ["Twenty-seven"], "lang": "en"}]},
                  {"speed_name": "28", "speed_values": [{"speed_synonym": ["Twenty-eight"], "lang": "en"}]},
                  {"speed_name": "29", "speed_values": [{"speed_synonym": ["Twenty-nine"], "lang": "en"}]},
                  {"speed_name": "30", "speed_values": [{"speed_synonym": ["Thirty"], "lang": "en"}]}
                ],
                "ordered": true
              },
              "reversible": false,
              "supportsFanSpeedPercent": false,
              "precision": 1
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
                      "setting_name": "normal",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal",
                            "Day",
                            "Off"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Off",
                            "Quita"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "night",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Night",
                            "Sleep",
                            "On"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "On",
                            "Enciende"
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
            "id": 20,
            "commands": [
              "tune set mode {mode}"
            ],
            "config": {
              "unique_name": "WhisperFlex2ModesTrait",
              "availableMode": {
                "defaultReturnName": "whisper_flex_mode_2",
                "defaultReturnSetting": "normal",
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
                  "name": "whisper_flex_mode_2",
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
                            "Natural",
                            "Low"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Natural"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "mid",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal",
                            "Medium"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Normal"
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
            "id": 21,
            "commands": [
              "tune set lock {childlockMode}"
            ],
            "config": {
              "unique_name": "ChildLock",
              "availableMode": {
                "defaultReturnName": "childlock_mode",
                "defaultReturnSetting": "off",
                "requestStatusPath": "latestData.fullData.lock"
              },
              "command_key": "childlockMode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "childlock_mode",
                  "command_key": "childlockMode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Childlock mode",
                        "Key Lock",
                        "Button Lock",
                        "Control Lock",
                        "Safety Lock"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo de bloqueo para niños"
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
          }
        ]
      },
      "space": {
        "name": null
      },
      "latestData": {
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "rhjqevdkzs4nwlbf",
        "data": {
          "temp": null,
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
          "time": "2026-06-16T20:21:42Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "rhjqevdkzs4nwlbf"
        },
        "fullData": {
          "time": "2026-06-16T20:21:42Z",
          "1": null,
          "10": null,
          "101": null,
          "103": null,
          "11": null,
          "12": null,
          "13": null,
          "14": null,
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
          "8": null,
          "9": null,
          "aq": null,
          "basel": null,
          "batcha": 0,
          "batlvl": 0,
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
          "err": null,
          "fan": null,
          "filres": null,
          "filter": null,
          "heatin": null,
          "horosc": 2,
          "hours": null,
          "hum": null,
          "ion": null,
          "laundr": null,
          "led": null,
          "lock": 0,
          "mode": 1,
          "night": 1,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "rhjqevdkzs4nwlbf",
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
          "sp": null,
          "speed": 4,
          "status": null,
          "status_valve": null,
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
          "temp": null,
          "tilt": null,
          "timer": 0,
          "timerr": null,
          "timrm": null,
          "tvoc": null,
          "unit": null,
          "verosc": 0,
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
        "latest": "2026-06-16T20:21:42"
      }
    }
  ],
  "errorMessage": null
}
```

</details>

## DUUX Whisper Flex Ultimate
<details>

<summary>Whisper Flex Ultimate</summary>

```
{
  "data": [
    {
      "id": 224742,
      "type": "27",
      "name": "DUUX.1.217029",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 40,
      "online": true,
      "connectionUpdateDate": "2026-06-17T09:30:22.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.3.10",
        "alexaDisplayCategories": "[\"FAN\"]",
        "name": "DUUX Whisper Flex Ultimate",
        "description": null,
        "googleDeviceType": "action.devices.types.FAN",
        "id": 40,
        "type": 27,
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
            "id": 12,
            "commands": [
              "tune set speed {fanSpeed}"
            ],
            "config": {
              "unique_name": "FanSpeedSetting30Trait",
              "currentFanSpeedSetting": {
                "requestStatusPath": "latestData.fullData.speed"
              }
            },
            "name": "FanSpeed",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableFanSpeeds": {
                "speeds": [
                  {"speed_name": "1", "speed_values": [{"speed_synonym": ["One"], "lang": "en"}]},
                  {"speed_name": "2", "speed_values": [{"speed_synonym": ["Two"], "lang": "en"}]},
                  {"speed_name": "3", "speed_values": [{"speed_synonym": ["Three"], "lang": "en"}]},
                  {"speed_name": "4", "speed_values": [{"speed_synonym": ["Four"], "lang": "en"}]},
                  {"speed_name": "5", "speed_values": [{"speed_synonym": ["Five"], "lang": "en"}]},
                  {"speed_name": "6", "speed_values": [{"speed_synonym": ["Six"], "lang": "en"}]},
                  {"speed_name": "7", "speed_values": [{"speed_synonym": ["Seven"], "lang": "en"}]},
                  {"speed_name": "8", "speed_values": [{"speed_synonym": ["Eight"], "lang": "en"}]},
                  {"speed_name": "9", "speed_values": [{"speed_synonym": ["Nine"], "lang": "en"}]},
                  {"speed_name": "10", "speed_values": [{"speed_synonym": ["Ten"], "lang": "en"}]},
                  {"speed_name": "11", "speed_values": [{"speed_synonym": ["Eleven"], "lang": "en"}]},
                  {"speed_name": "12", "speed_values": [{"speed_synonym": ["Twelve"], "lang": "en"}]},
                  {"speed_name": "13", "speed_values": [{"speed_synonym": ["Thirteen"], "lang": "en"}]},
                  {"speed_name": "14", "speed_values": [{"speed_synonym": ["Fourteen"], "lang": "en"}]},
                  {"speed_name": "15", "speed_values": [{"speed_synonym": ["Fifteen"], "lang": "en"}]},
                  {"speed_name": "16", "speed_values": [{"speed_synonym": ["Sixteen"], "lang": "en"}]},
                  {"speed_name": "17", "speed_values": [{"speed_synonym": ["Seventeen"], "lang": "en"}]},
                  {"speed_name": "18", "speed_values": [{"speed_synonym": ["Eighteen"], "lang": "en"}]},
                  {"speed_name": "19", "speed_values": [{"speed_synonym": ["Nineteen"], "lang": "en"}]},
                  {"speed_name": "20", "speed_values": [{"speed_synonym": ["Twenty"], "lang": "en"}]},
                  {"speed_name": "21", "speed_values": [{"speed_synonym": ["Twenty-one"], "lang": "en"}]},
                  {"speed_name": "22", "speed_values": [{"speed_synonym": ["Twenty-two"], "lang": "en"}]},
                  {"speed_name": "23", "speed_values": [{"speed_synonym": ["Twenty-three"], "lang": "en"}]},
                  {"speed_name": "24", "speed_values": [{"speed_synonym": ["Twenty-four"], "lang": "en"}]},
                  {"speed_name": "25", "speed_values": [{"speed_synonym": ["Twenty-five"], "lang": "en"}]},
                  {"speed_name": "26", "speed_values": [{"speed_synonym": ["Twenty-six"], "lang": "en"}]},
                  {"speed_name": "27", "speed_values": [{"speed_synonym": ["Twenty-seven"], "lang": "en"}]},
                  {"speed_name": "28", "speed_values": [{"speed_synonym": ["Twenty-eight"], "lang": "en"}]},
                  {"speed_name": "29", "speed_values": [{"speed_synonym": ["Twenty-nine"], "lang": "en"}]},
                  {"speed_name": "30", "speed_values": [{"speed_synonym": ["Thirty"], "lang": "en"}]}
                ],
                "ordered": true
              },
              "reversible": false,
              "supportsFanSpeedPercent": false,
              "precision": 1
            }
          },
          {
            "id": 19,
            "commands": [
              "tune set mode {mode}"
            ],
            "config": {
              "unique_name": "WhisperFlexModesTrait",
              "availableMode": {
                "defaultReturnName": "whisper_flex_mode",
                "defaultReturnSetting": "normal",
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
                  "name": "whisper_flex_mode",
                  "command_key": "mode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Mode"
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
                      "setting_value": "2",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Night",
                            "Low"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Noche"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "mid",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal",
                            "Medium"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Normal"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "high",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Natural",
                            "Max"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Natural"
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
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "cjsa4k7tqbpuyq3l",
        "data": {
          "temp": null,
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
          "time": "2026-06-23T20:43:00Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "cjsa4k7tqbpuyq3l"
        },
        "fullData": {
          "time": "2026-06-23T20:43:00Z",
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
          "8": null,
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
          "err": null,
          "fan": null,
          "filres": null,
          "filter": null,
          "heatin": null,
          "horosc": null,
          "hours": null,
          "hum": null,
          "ion": null,
          "laundr": null,
          "led": null,
          "lock": null,
          "mode": 2,
          "night": null,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "cjsa4k7tqbpuyq3l",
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
          "sp": 17,
          "speed": 6,
          "status": null,
          "status_valve": null,
          "swing": 3,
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
          "temp": null,
          "tilt": 2,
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
        "latest": "2026-06-23T20:43:00"
      }
    }
  ],
  "errorMessage": null
}
```

</details>

## Duux Whisper Flex Elevate
<details>

<summary>Whisper Flex Elevate</summary>

```
{
  "data": [
    {
      "id": 349970,
      "type": "59",
      "name": "DUUX.1.339023",
      "displayName": null,
      "owner": "storage",
      "deviceId": "**REDACTED**",
      "sensorTypeId": 70,
      "online": true,
      "connectionUpdateDate": "2026-06-06T10:32:15.000Z",
      "connectionType": "mqtt",
      "sensorType": {
        "fwVersion": "14.5.0",
        "alexaDisplayCategories": "[\"FAN\"]",
        "name": "Duux Whisper Flex Elevate",
        "description": "Duux Whisper Flex Elevate",
        "googleDeviceType": "action.devices.types.FAN",
        "id": 70,
        "type": 59,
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
            "id": 6,
            "commands": [
              "tune set speed {fanSpeed}"
            ],
            "config": {
              "unique_name": "FanSpeedSetting26Trait",
              "currentFanSpeedSetting": {
                "requestStatusPath": "latestData.fullData.speed"
              }
            },
            "name": "FanSpeed",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableFanSpeeds": {
                "speeds": [
                  {"speed_name": "1", "speed_values": [{"speed_synonym": ["One"], "lang": "en"}]},
                  {"speed_name": "2", "speed_values": [{"speed_synonym": ["Two"], "lang": "en"}]},
                  {"speed_name": "3", "speed_values": [{"speed_synonym": ["Three"], "lang": "en"}]},
                  {"speed_name": "4", "speed_values": [{"speed_synonym": ["Four"], "lang": "en"}]},
                  {"speed_name": "5", "speed_values": [{"speed_synonym": ["Five"], "lang": "en"}]},
                  {"speed_name": "6", "speed_values": [{"speed_synonym": ["Six"], "lang": "en"}]},
                  {"speed_name": "7", "speed_values": [{"speed_synonym": ["Seven"], "lang": "en"}]},
                  {"speed_name": "8", "speed_values": [{"speed_synonym": ["Eight"], "lang": "en"}]},
                  {"speed_name": "9", "speed_values": [{"speed_synonym": ["Nine"], "lang": "en"}]},
                  {"speed_name": "10", "speed_values": [{"speed_synonym": ["Ten"], "lang": "en"}]},
                  {"speed_name": "11", "speed_values": [{"speed_synonym": ["Eleven"], "lang": "en"}]},
                  {"speed_name": "12", "speed_values": [{"speed_synonym": ["Twelve"], "lang": "en"}]},
                  {"speed_name": "13", "speed_values": [{"speed_synonym": ["Thirteen"], "lang": "en"}]},
                  {"speed_name": "14", "speed_values": [{"speed_synonym": ["Fourteen"], "lang": "en"}]},
                  {"speed_name": "15", "speed_values": [{"speed_synonym": ["Fifteen"], "lang": "en"}]},
                  {"speed_name": "16", "speed_values": [{"speed_synonym": ["Sixteen"], "lang": "en"}]},
                  {"speed_name": "17", "speed_values": [{"speed_synonym": ["Seventeen"], "lang": "en"}]},
                  {"speed_name": "18", "speed_values": [{"speed_synonym": ["Eighteen"], "lang": "en"}]},
                  {"speed_name": "19", "speed_values": [{"speed_synonym": ["Nineteen"], "lang": "en"}]},
                  {"speed_name": "20", "speed_values": [{"speed_synonym": ["Twenty"], "lang": "en"}]},
                  {"speed_name": "21", "speed_values": [{"speed_synonym": ["Twenty-one"], "lang": "en"}]},
                  {"speed_name": "22", "speed_values": [{"speed_synonym": ["Twenty-two"], "lang": "en"}]},
                  {"speed_name": "23", "speed_values": [{"speed_synonym": ["Twenty-three"], "lang": "en"}]},
                  {"speed_name": "24", "speed_values": [{"speed_synonym": ["Twenty-four"], "lang": "en"}]},
                  {"speed_name": "25", "speed_values": [{"speed_synonym": ["Twenty-five"], "lang": "en"}]},
                  {"speed_name": "26", "speed_values": [{"speed_synonym": ["Twenty-six"], "lang": "en"}]}
                ],
                "ordered": true
              },
              "reversible": false,
              "supportsFanSpeedPercent": false,
              "precision": 1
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
                      "setting_name": "normal",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal",
                            "Day",
                            "Off"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Off",
                            "Quita"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "night",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Night",
                            "Sleep",
                            "On"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "On",
                            "Enciende"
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
            "id": 22,
            "commands": [
              "tune set mode {mode}"
            ],
            "config": {
              "unique_name": "WhisperFlexElevateModesTrait",
              "availableMode": {
                "defaultReturnName": "whisper_flex_mode",
                "defaultReturnSetting": "normal",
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
                  "name": "whisper_flex_mode",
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
                      "setting_name": "natural",
                      "setting_value": "1",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Natural"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Natural"
                          ],
                          "lang": "es"
                        }
                      ]
                    },
                    {
                      "setting_name": "normal",
                      "setting_value": "0",
                      "setting_values": [
                        {
                          "setting_synonym": [
                            "Normal"
                          ],
                          "lang": "en"
                        },
                        {
                          "setting_synonym": [
                            "Normal"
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
            "id": 23,
            "commands": [
              "tune set ion {ionMode}"
            ],
            "config": {
              "unique_name": "IonizerMode",
              "availableMode": {
                "defaultReturnName": "ionizer_mode",
                "defaultReturnSetting": "off",
                "requestStatusPath": "latestData.fullData.ion"
              },
              "command_key": "ionMode"
            },
            "name": "Modes",
            "queryOnly": 0,
            "type": "command",
            "settings": {
              "availableModes": [
                {
                  "name": "ionizer_mode",
                  "command_key": "ionMode",
                  "name_values": [
                    {
                      "name_synonym": [
                        "Ionizer mode"
                      ],
                      "lang": "en"
                    },
                    {
                      "name_synonym": [
                        "Modo Ionizador"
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
          }
        ]
      },
      "space": {
        "name": "Woonkamer"
      },
      "latestData": {
        "deviceId": "**REDACTED**",
        "pluginName": "tune",
        "pluginUid": "krxydl691jhzajgh",
        "data": {
          "temp": null,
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
          "time": "2026-06-23T20:43:08Z",
          "sensor": "**REDACTED**",
          "zt1": null,
          "zt2": null,
          "zt3": null,
          "zt4": null,
          "pluginName": "tune",
          "pluginUid": "krxydl691jhzajgh"
        },
        "fullData": {
          "time": "2026-06-23T20:43:08Z",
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
          "8": null,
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
          "err": null,
          "fan": null,
          "filres": null,
          "filter": null,
          "heatin": null,
          "horosc": 0,
          "hours": null,
          "hum": null,
          "ion": 0,
          "laundr": null,
          "led": null,
          "lock": null,
          "mode": 1,
          "night": 0,
          "p03": null,
          "pluginId": null,
          "pluginName": "tune",
          "pluginUid": "krxydl691jhzajgh",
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
          "sp": null,
          "speed": 10,
          "status": null,
          "status_valve": null,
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
          "temp": null,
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
        "latest": "2026-06-23T20:43:08"
      }
    }
  ],
  "errorMessage": null
}
```

</details>