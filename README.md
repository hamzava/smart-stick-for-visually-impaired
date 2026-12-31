<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Smart Stick. Helps visually impaired people avoid obstacles, and texts their location to a contact in an emergency.">
</picture>

## See it working

▶ [Watch the demo video](https://www.youtube.com/watch?v=r47kOy3oFZc)

<img src="assets/stick-sensors.jpg" width="520" alt="The two ultrasonic sensors mounted on the stick, angled slightly left and right">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stats-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats.svg" width="100%" alt="First warning tone: 45 cm. Urgent warning tone: 30 cm. Texts a map link to a contact: 1 press. Cost of the main parts: £70.87.">
</picture>

## What it does

- **Warns of obstacles.** Two ultrasonic sensors point slightly left and right. Each side has its own buzzer tone, and the tone changes as the obstacle gets closer.
- **Calls for help.** One press of the SOS button reads the GPS position and texts a Google Maps link to a chosen contact.
- **Draws attention.** After an SOS, two LEDs flash for five minutes so people nearby can find the user.

## Design decisions

- **Two sensors, not one.** Angling them apart lets the stick tell the user which side the obstacle is on.
- **One module talks at a time.** The GPS and GSM modules both use software serial ports, and the Arduino can only listen to one. The code switches between them.
- **Low cost.** The main parts came to £70.87, excluding small parts and labour.

## Status

- [x] Final-year BEng project, built and tested
- [x] Obstacle warnings, SOS text and GPS location working together

## Main parts

| Part | Job |
|---|---|
| Arduino Nano (ATmega328) | Main controller |
| 2 × HC-SR04 | Ultrasonic distance sensors |
| NEO-6M | GPS position |
| SIM800L | Sends the SOS text |
| Lithium-ion batteries | Rechargeable power |

## Files

- [Software](Software): Arduino code. `final_v9` is the finished version. Set your own contact number before uploading it.
- [Hardware](Hardware): schematic, block diagram and Gerbers
- [Final report](Final%20Year%20Report%20-%20Final%20Deadline%20Version.pdf): research, design and testing
