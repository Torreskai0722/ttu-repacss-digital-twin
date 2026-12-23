# REPACSS data hall digital twin

This is the site at https://liangkai.org/ttu-repacss-digital-twin/. It plays a
recorded inspection of a data hall by a Clearpath Ridgeback with two Franka
arms. Everything is simulated: all temperatures and faults are invented.

This repository holds only the built site. The source is the `robot` branch of
[repacss-digital-twin](https://github.com/Ambient-Intelligence-Lab-UMich-EECS/repacss-digital-twin/tree/robot),
built from commit `ab52036`. To rebuild it there:

```sh
cd web
VITE_ROBOT= npm run build -- --mode replay --base /ttu-repacss-digital-twin/ --outDir ../build/ttu-repacss-digital-twin
```

Then change `<html ` to `<html data-replay ` in the new `index.html`, and copy
the contents of that folder over the files here.

The licences of the software and robot models are in `LICENSES.md` and
`licenses/`.
