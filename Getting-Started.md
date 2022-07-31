# Prerequisites

HX711 and Qt5 are required. Users can use following script to install:

*git clone --depth= 1 https://github.com/endail/hx711*

*cd hx711*

*make && sudo make install*

# Build Application Manually

1. Get the “HX711_demo” package. And put it under the “projects” folder.

2. Install Dependency with Script (HX711)
   
   *git clone --depth= 1 https://github.com/endail/hx711*

   *cd hx711*

   *make && sudo make install*

3. Find the “HX711_demo.pro” document and build it.

   ![img](https://lh5.googleusercontent.com/MzI1-beLc5qw_cS1BgAZZ0dVY1XFyghD_zjMkAlmKZObpokp1i4jbMwG46YEyNqzM6dDSmIUFHksKKo2GSfyzqZVl_TcbfUQtfWCwKm9cr77IcSB_Qjl_Gnx7JDavtG5A2NsKYAYvOX6tgfp)

4. Find the “build-hx711_demo-Desktop-Debug” folder

   ![img](https://lh5.googleusercontent.com/CFFp4tZ-XNDc-e1uePOnMQ9EOVCuvxT19eZtcL_TNdX5aRHztTgOl1bFad3SVOYaRnW-PANLCy3IcKqskE0jOyIOjcoAq9-M1a9Ns2jLqvFYOsjjps7oPtDliq8ukelk101GM4T_82WKc2xO)

5. Run the application

   *cd projects/build-hx711_demo-Desktop-Debug*

   *./HX711_demo*
