Here is a descriptor file based on Configuration Parameter Descriptors defined by @forman in [here](https://github.com/DeDop/dedop-core/wiki/Configuration-Files-BN-Forms). 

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
         {"type": "enabled", "condition": "N_looks_stack_cnf > 4" },
         {"type": "value_min", "expression": "N_looks_stack_cnf + 1" }
    ]
  },
  "zp_fact_range_cnf": {
    "data_type": "integer",
    "description": "Zero padding factor used during range compression",
    "unit": null,
    "condition": "flag_avoid_zeros_in_multilooking_cnf == null"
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