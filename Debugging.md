# Debug the locally running application

Debugging using IntelliJ features, and the embedded Spring Boot Tomcat is actually very simple.

1. Set the breakpoint at the desired place

![local_debugging1](./assets/debugging/local_debugging1.png)

---

2. Start the main application in debug mode

![local_debugging2](./assets/debugging/local_debugging2.png)

---

3. For example: Trigger the rest controller using the Swagger functions

![local_debugging3](./assets/debugging/local_debugging3.png)

---

4. You will be automatically directed to the IntelliJ app when the program goes through your breakpoint
   (The tick at the breakpoint is a good sign that this code point will be run through in debug mode)

5. You can see the state of the variables
6. You can use IntelliJ functions to perform step-by-step debugging

![local_debugging4](./assets/debugging/local_debugging4.png)

---



# Debug the running application in the Docker container

todo: describe
