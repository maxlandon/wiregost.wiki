
As Wiregost integrates all payloads from Sliver, it thus integrates stager payloads and their listeners.

The process incurred by a stager in Wiregost is the following:

### Preparation 

#### *Stage*
1) With a `multi/single/reverse` payload module, an implant is generated in shellcode/shared_library format.
2) A listener is started, ready to accept connection from the implant.

#### *Stager*
3) A `multi/stager/reverse` module is loaded 
4) A stager is generated with the MSFvenom utility, with a lhost/lport address and a protocol (tcp/http/https).
5) A staging listener, holding the implant generated in 1) in the form of bytes, is listening for incoming connections

### Execution
6) The stager code is executed on a target, and connects back to the staging listener.
7) The staging listener sends its implant as bytes.
8) The stager executes these bytes, thus instantiating a new Ghost implant.
9) This new implant connects back to its listener started in 2)


----
## Example

Below is an example of the previously describded process:

1,2) Generate an implant in shared_library format, and start its associated listener:

![http-dll-stage](./.pics/http-dll-stage.png)

3) A TCP stager module is loaded, and we check its options: 

![tcp-stager-module](./.pics/tcp-stager-module.png)

4) A stager is generated (using the msfvenom program, and given the module's options), and we print the ouput to the console:

![generate-stager](./.pics/generate-stager.png)

5) We start a listener associated to the stager `lhost:lport`, and we tell it to serve the HTTP implant generated in 1). Implant names that
are in the correct format (shared_library/shellcode) are autocompleted, so if no name is propsed, it means no implants are in the good format.
We print the job:

![job-tcp-stager](./.pics/job-tcp-stager.png)

6,7) We execute the stager on the target, and we see the staging listener serving its payload:

![stager-serving-stage](./.pics/stager-serving-stage.png)

8,9) The stager executes the bytes it just received, and thus instantiates a new implant session, which connects back to its listener started in 1):

![stage-connects-back](./.pics/stage-connects-back.png)
