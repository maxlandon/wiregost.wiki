Code Structure

At the higher level, the code structure of Wiregost is the following:

* `client/`         - Console client code
* `server/`         - C2 Server code
* `ghost/`          - Implants code
* `modules/`        - All modules available (implants, post, etc...)
* `protobuf/`       - Protobuf message (core of the capabilities of Wiregost)
* `data_service/`   - Data Service code

----

For a complete readability of the codebase and an easy browsing of it, all of the above
directories, as well as most of their subpackages, include a README explaining their
roles and their respective contents.

Example:
![README](./.pics/codebase-readmes.png)
