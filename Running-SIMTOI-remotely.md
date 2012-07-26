SIMTOI requires a local window manager that supports OpenGL and OpenCL.  This requirement inhibits SIMTOI being executed over a forwarded X11 session.  However; on systems supporting X11, SIMTOI (really QT) permits you to execute a program on a running remote X11 session.  Running

```
./simtoi -display pc:x
```

will start SIMTOI on X11 session 'x' on the computer named 'pc'.  Of course you won't be able to see the GUI, but if you have pre-defined models or a shell script, you can execute a minimization: 

```
./simtoi -d data_ [-d data_1 ... -d data_n] -m model.json -w width -s scale -e minimizer -c -display pc:session
```