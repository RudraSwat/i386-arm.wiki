To be able to run X11 apps, run the following in the main terminal:

```
xhost +localhost
```

and the following in the i386-arm environment:

```
export DISPLAY=:0
<RUN-YOUR-X11-PROGRAMS>
```

Note that all the above commands need to be run on each log-in.