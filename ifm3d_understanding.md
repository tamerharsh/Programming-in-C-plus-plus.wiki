Basically ifm3d is a C++ based library which helps to configure camera , retrive various chunks in a frame, implement own image container and do miscellaneous activities software update and command line tools.

It is organised into modules namely :-
1. camera
2. framegrabber
3. image
4. opencv
5. swupdater
6. tools


## Module:-camera
* It is used to configure the camera like IP, filter type to used, fps etc. It uses XMLRPC protocol.

## Module Frame grabber
* It is used to set the schema to be used by the camera frame and helps to implement pcic.
* It uses  nice features and idioms of C++
1. CRTP - continuously recurring template pattern.
2. std::atomic .
3. Pimpl idom.
4. std::condition_variable.
5. Use of async messaging protocol using Boost::asio.
6. Use of Multithreading.
7. Use of wrapper layer in defining the functions.


