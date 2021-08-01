Welcome to the Java-SPI-learning wiki!

一、Background（背景）
SPI，全称Service Provider Interfaces，服务提供接口。是Java 6提供的一套供第三方实现或扩展使用的技术体系。主要通过解耦服务具体实现以及服务使用，使得程序的可扩展性大大增强，甚至可插拔。


二、Terms and Definitions of Java SPI（实现四步骤）

2.1 Service Provider Interface（服务接口约定）
2.2 Service Provider （服务实现）
2.3 /META-INF/services/ （服务注册）
2.4 ServiceLoader （服务加载）
At the heart of the SPI is the ServiceLoader class. This has the role of discovering and loading implementations lazily. It uses the context classpath to locate provider implementations and put them in an internal cache.

* CurrencyNameProvider: provides localized currency symbols for the Currency class.
* LocaleNameProvider: provides localized names for the Locale class.
* TimeZoneNameProvider: provides localized time zone names for the TimeZone class.
* DateFormatProvider: provides date and time formats for a specified locale.
* NumberFormatProvider: provides monetary, integer and percentage values for the NumberFormat class.
* Driver: as of version 4.0, the JDBC API supports the SPI pattern. Older versions uses the Class.forName() method to load drivers.
* PersistenceProvider: provides the implementation of the JPA API.
* JsonProvider: provides JSON processing objects.
* JsonbProvider: provides JSON binding objects.
* Extension: provides extensions for the CDI container.
* ConfigSourceProvider: provides a source for retrieving configuration properties.




