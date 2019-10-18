Scale provides a number of ways to feed data to your job and to capture outputs for you. Our goal is to always provide you the simplest experience when integrating with Scale, which is evidenced by conventions we've established to interface with Scale. The most common use case is to define one or more required input and produced output files via your Seed interface. Take the following Seed interface, as an example:

```
{
  "seedVersion": "1.0.0",
  "job": {
    "name": "image-watermark",
    "jobVersion": "0.1.0",
    "packageVersion": "0.1.0",
    "title": "Image Watermarker",
    "description": "Processes an input PNG and outputs watermarked PNG.",
    "maintainer": {
      "name": "John Doe",
      "email": "jdoe@example.com"
    },
    "timeout": 30,
    "interface": {
      "command": "${INPUT_IMAGE} ${OUTPUT_DIR}",
      "inputs": {
        "files": [
          {
            "name": "INPUT_IMAGE"
          }
        ]
      },
      "outputs": {
        "files": [
          {
            "name": "OUTPUT_IMAGE",
            "pattern": "*_watermark.png"
          }
        ]
      }
    },
    "resources": {
      "scalar": [
        {
          "name": "cpus",
          "value": 1
        },
        {
          "name": "mem",
          "value": 64
        }
      ]
    },
    "errors": [
      {
        "code": 1,
        "name": "image-Corrupt-1",
        "description": "Image input is not recognized as a valid PNG.",
        "category": "data"
      },
      {
        "code": 2,
        "name": "algorithm-failure"
      }
    ]
  }
}
```

## Input

When Scale launches this job it will provide the following at run-time:

* Environment variables (most required by Seed: https://ngageoint.github.io/seed/seed.html#variable-injection)
** `ALLOCATED_CPUS`: The CPU cores (can be fractional) dedicated
** `ALLOCATED_MEM`: The memory (in Mebibytes) allocated
** `INPUT_IMAGE`: The absolute path to the input file
** `INPUT_METADATA`: The absolute path to Scale metadata in JSON format. This provides detailed information on all inputs that are provided both from a job or the recipe which it is contained in.
** `OUTPUT_DIR`: The absolute path to where you must write output files and metadata.

## Outputs

Scale will provide capture of the output file for you. Your algorithm must write its output image to a name that matches `$OUTPUT_DIR/*_watermark.png`. Thats all there is to it! There are more advanced options that are documented below.
