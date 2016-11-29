# LTC2983 Network Architecture 
## Build Requirements
1. GCC 6.2.0 (Recommended)

1. Boost 1.62 (Recommended)

1. CMake 3.4.1 (Required)

## Classes
### LTC2983_SESSION: ltc2983_session
Contains the TCP server acceptor for client connections. Requires a reference to an io_service and ltc2983 object. The LTC2983 service could in theory be a new instance of the ltc2983 object for every session. This is a bad idea when used with the raspberryPi LTC2983 hat because there is at max one IO service for the SPI channels. Data concurrency would be jeopardized locally unless there is more than one hat present or some SPI expander is used.

