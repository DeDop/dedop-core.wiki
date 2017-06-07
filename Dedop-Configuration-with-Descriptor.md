Here is a descriptor file based on Configuration Parameter Descriptors defined by @forman in [here](https://github.com/DeDop/dedop-core/wiki/Configuration-Files-BN-Forms). 
```
{
  # basic parameter
  parameter1: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit
  },
  # parameter with options as the value
  parameter2: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "value_set": [
      option1,
      option2,
      option3,
      option4
    ]
  },
  # parameter with a value range
  parameter3: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "value_range": [
      minRange,
      maxRange
    ]
  },
  # parameter with a value dependency to other parameter
  parameter4: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "dependencies": [
      {
        "name": parameter3,
        "relation": "value",
        "value": value
      }
    ]
  },
  # parameter with advanced expression dependency to other parameter
  parameter5: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "dependencies": [
      {
        "name": parameter3,
        "relation": "is_true",
        "value": expression
      }
    ]
  },
  # parameter with advanced expression dependency to other parameter
  parameter6: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "dependencies": [
      {
        "name": parameter3,
        "relation": "is_false",
        "value": expression
      }
    ]
  },
  # parameter with existential dependency to other parameter
  parameter7: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "dependencies": [
      {
        "name": parameter3,
        "relation": "is_null"
      }
    ]
  },
  # parameter with multiple dependencies
  parameter8: {
    "data_type": dataType,
    "description": parameterDescription,
    "unit": unit,
    "dependencies": [
      {
        "name": parameter1,
        "relation": "is_null"
      },
      {
        "name": parameter3,
        "relation": "is_value",
        "value": value
      }
    ]
  }
}
```

# Sample Dedop CNF descriptor: 

The following snippet shows a sample CNF descriptor based on the current CNF file. Some information like the dependencies may not be accurate, @mark-ep please review. 

```json
{
  "flag_avoid_zeros_in_multilooking_cnf": {
    "data_type": "boolean",
    "description": "Flag that indicates if the samples set to zero in the beams will be avoided when averaging in multi-looking: No (false); Yes (true)",
    "unit": "flag"
  },
  "flag_azimuth_windowing_method_cnf": {
    "data_type": "string",
    "description": "Flag the sets the azimuth windowing method: Disabled ('none'); Boxcar ('boxcar'); Hamming ('hamming'); Hanning ('hanning')",
    "unit": "flag",
    "value_set": [
      "none",
      "boxcar",
      "hamming",
      "hanning"
    ]
  },
  "azimuth_window_width_cnf": {
    "data_type": "integer",
    "description": "Width of Azimuth window (minimum value: 32, maximum value: 64)",
    "unit": "count",
    "value_range": [
      32,
      64
    ]
  },
  "N_looks_stack_cnf": {
    "data_type": "integer",
    "description": "Number of looks in 1 stack",
    "unit": null,
    "dependencies": [
      {
        "name": "flag_azimuth_windowing_method_cnf",
        "relation": "value",
        "value": "hanning"
      }
    ]
  },
  "flag_window_delay_alignment_method_cnf": {
    "data_type": "integer",
    "description": "Flag to indicate the window delay alignment method: Surface dependent (0); Beam max integrated power (1); Satellite position above surface (2); Look angle 0 (3); Doppler angle 0 (4)",
    "unit": null,
    "value_range": [
      0,
      4
    ],
    "dependencies": [
      {
        "name": "N_looks_stack_cnf",
        "relation": "is_true",
        "value": "${value} > 4"
      }
    ]
  },
  "zp_fact_range_cnf": {
    "data_type": "integer",
    "description": "Zero padding factor used during range compression",
    "unit": null,
    "dependencies": [
      {
        "name": "flag_avoid_zeros_in_multilooking_cnf",
        "relation": "is_null"
      }
    ]
  },
  "flag_antenna_weighting_cnf": {
    "data_type": "boolean",
    "description": "Flag that activates the antenna weighting: Deactivated (false); Activated (true)",
    "unit": null,
    "dependencies": [
      {
        "name": "flag_avoid_zeros_in_multilooking_cnf",
        "relation": "is_null"
      },
      {
        "name": "azimuth_window_width_cnf",
        "relation": "is_value",
        "value": 40
      }
    ]
  }
}
```