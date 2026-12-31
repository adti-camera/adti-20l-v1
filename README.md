# ADTi 20L V1 Mapping Camera

The ADTi 20L V1 is a 20MP APS-C drone mapping camera aimed at cost-effective, entry-level photogrammetric mapping, in a lightweight ABS injection-molded case with a 2 inch mini touch screen.

Official product page: [https://www.adti.camera/products/adti-20mp-20l-v1-aps-c-drone-mapping-cameras](https://www.adti.camera/products/adti-20mp-20l-v1-aps-c-drone-mapping-cameras)

> This documentation set is prepared from the official ADTi product
> page above. Anything the page does not state is marked as not
> specified / to confirm in the specifications — verify against your
> unit's user manual before integration or flight.

## Highlights

- 20MP APS-C Sony CMOS sensor
- Lightweight ABS injection-molded case (122 g camera body per feature list)
- Compact body, 77 × 62 × 38.7 mm per feature list
- JPEG / RAW / RAW+JPEG stills
- HDMI HD video output
- 2 inch mini touch screen

## Power

10–25 V DC or 12–25 V DC (the product page lists both — confirm before use). Avoid noisy, unregulated wall AC-DC adapters; use a clean
supply or the aircraft power system. Recommended shutter interval:
1.5 s per capture.

## Geotagging

The official product page does not specify a geotagging or POS function for the 20L V1. Do not assume real-time EXIF geotagging or hot-shoe feedback; confirm the workflow in the user manual.

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- No MAVLink serial triggering

Set parameters with the buttons on the ADTi control screen.

Video: HDMI video output. RTSP requires an additional module, available from the ADTi website.

## Documentation

- [Specifications](specifications/adti-20l-v1-specifications.md)
- [Flight controller connection and parameters (ArduPilot / PX4)](guides/flight-controller-connection.md)
- [QGroundControl guide](guides/qgroundcontrol.md)
- [Mission Planner guide](guides/mission-planner.md)
- [Camera Assistant software](software/README.md)
- [Documentation history](CHANGELOG.md)

## Notes

- Trigger interface, geotagging/POS, MAVLink/SDK, lens options and Camera Assistant support are not specified on the page; size, weight and power are listed inconsistently (see specifications).
