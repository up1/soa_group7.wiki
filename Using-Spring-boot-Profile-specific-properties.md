- TODO add images and example

Spring Profiles provide a way to segregate parts of your application configuration and make it only available in certain environments.

At first, Spring load `application.properties` and then load the **Default** profile `application-default.properties` (if no any proflie provide in environment variable or program arguments)

To use specific profile, we need to pass `--spring.profiles.active={profile_name_list}`, example `--spring.profiles.active=development`, Spring will load the `application-{profile_name}.properties`, in this case will load `application-development.properties` after load `application.properties`. The properties in specific-profile will override the `application.properties` if have the same setting key

More:
- [Externalized Configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html)
- [Profiles](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-profiles.html)
- [Properties & configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/howto-properties-and-configuration.html#howto-change-configuration-depending-on-the-environment)