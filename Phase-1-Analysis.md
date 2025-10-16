A detailed guide on Phase 1 of the project

# Light

Photosynthesis is the process of converting light into energy. A plants leaf act just like a solar panel, chlorophyll a pigment in the leaf acts as the inner panel itself. When we are talking about light we generally include the following:

## Color

The wavelength of light is an important factor, naturally chlorophyll bounces green light back (thus we see plants green) and absorbs different wave lengths best at different stages of growth and the type of crop.

There is quite a huge difference between the wave lengths of PAR (photosynthetic active radiation) and lumans as shown by the image below:

<img width="373" height="288" alt="image" src="https://github.com/user-attachments/assets/1d9d7668-a0fb-4800-8ddd-132c16b911f3" />

A spectral sensor is needed to figure the wavelength of the photon. DLI (Daily Light Integral) is the sum of all photosynthetically active photons (400–700 nm) that reach a plant in one day, expressed in:

Basically data will be gathered from a spectral sensor, and fed through an AI system detecting the appropriate DLI based on a multitude of factors.

## Intensity

Reading the above, you'll conclude that for intensity we can't use something like LUX. PPFD (Photosynthetic photon flux density) is the amount of micro-moles of photons per square meter per second.

A deep dive into the sensor variability has led me to skip on a PPFD sensor and opt in for a rough estimation of PPFD from LUX, this is due to the high cost amount of these sensors.

## Sensors

Two different sensors `BH1750` and `AS7341` will be used for Phase 1 of the project

# Thanks
[Source of most, if-not all the current research please support him](https://www.youtube.com/@humblegrowth)