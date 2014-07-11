This is because JRE is used in your development IDE instead of JDK. 

The following steps are for Eclipse only, so if you are using Netbeans, InteliJ or other, you will have to deal with this issue on your own.

1. Do mouse righ click on project and select _Build Path / Configure Build Path_,
2. Open Libraries tab and select _JRE System Library_, click on _Edit_ button,
3. If you **have** JDK available on the list, choose it and press _Finish_ and then _Ok_ button. The problem should be fixed now.
4. If you **do not** have JDK on the list:
 * Install JDK (OpenJDK, Oracle, or whatever),
 * Restart Eclipse.
5. If installing JDK was not enough and you still have the same issue after restarting Eclipse, then:
 * In Eclipse window select from menu _Window / Preferences_,
 * Expand branch _Java / Installed JREs_,
 * Click on _Add_ button, choose _Standard VM_,
 * Click on _Directory_ and select the folder where you installed JDK (JARs list should appear after it's done),
 * Click on _Finish_,
 * From the list of _Installed JREs_ list choose the newly added JDK and press _Ok_ button.
6. After the workspace is rebuild the problem should be gone.