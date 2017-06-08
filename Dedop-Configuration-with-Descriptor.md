Here is a descriptor file based on Configuration Parameter Descriptors defined by @forman in [here](https://github.com/DeDop/dedop-core/wiki/Configuration-Files-BN-Forms). 

# Sample Dedop CNF descriptor: 

The following snippet shows a sample CNF descriptor based on the current CNF file. Some information like the dependencies may not be accurate, @mark-ep please review. 

```json
{
  "__metainf__": {
    "version": 1,
    "changelog": [
      {
        "version": 0,
        "parameters": [],
        "comment": "initial version"
      },
      {
        "version": 1,
        "parameters": [
          [
            "flag_azimuth_processing_method_cnf",
            "*",
            "integer codes changed to text enum"
          ]
        ],
        "comment": "Update to azimuth processing method flag"
      }
    ]
  },
  "flag_avoid_zeros_in_multilooking_cnf": {
    "data_type": "boolean",
    "description": "Flag that indicates if the samples set to zero in the beams will be avoided when averaging in multi-looking: No (false); Yes (true)",
    "unit": "flag"
  },
  "flag_azimuth_windowing_method_cnf": {
    "comment": "this is a parameter with value options",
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
    "comment": "this is a parameter with value range",
    "data_type": "integer",
    "description": "Width of Azimuth window (minimum value: 32, maximum value: 64)",
    "unit": "count",
    "value_range": [
      32,
      64
    ]
  },
  "N_looks_stack_cnf": {
    "comment": "this is a parameter with a value dependency to other parameter",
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
    "comment": "this is a parameter with an expression dependency to other parameter (not implemented right now)",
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
        "value": "N_looks_stack_cnf > 4"
      }
    ]
  },
  "zp_fact_range_cnf": {
    "comment": "this is a parameter with an existential dependency to other parameter (not implemented right now)",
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
    "comment": "this is a parameter with multiple dependencies to other parameter(s)",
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

# Sample Dedop CNF instance

This is a sample CNF file based on the above CNF descriptor.

```json
{
  "version": 1,
  "flag_avoid_zeros_in_multilooking_cnf": true,
  "flag_azimuth_windowing_method_cnf": "hanning",
  "azimuth_window_width_cnf": 48,
  "N_looks_stack_cnf": 20,
  "flag_window_delay_alignment_method_cnf": 2
}
```