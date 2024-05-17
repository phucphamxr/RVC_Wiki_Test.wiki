# 1. Install dependencies

   * Install dependencies as guidelines for Windows at https://docs.zephyrproject.org/latest/develop/getting_started/index.html#install-dependencies

# 2. Get Zephyr and install Python dependencies

   * Open a cmd.exe terminal window as a regular user

   * Install west:

        `pip3 install -U west`

       <img width="677" alt="windows_install_west" src="https://github.com/renesas/zephyr/assets/128015361/5ede43f3-e2bd-428b-9cce-5cd777bdbdc7">

   * Get the Zephyr source code:

        `cd %HOMEPATH%`

        `west init -m https://github.com/renesas/zephyr.git --mr ra8-support-PR1.3 zephyrproject`

        <img width="677" alt="Windows_west_init_2" src="https://github.com/renesas/zephyr/assets/128015361/8749fa30-9b6f-4eaa-908e-6ae3a51d8945">

        `cd zephyrproject`

        `west update`

       <img width="674" alt="Windows_west_update" src="https://github.com/renesas/zephyr/assets/128015361/991aaa51-5b69-42c0-afa6-663a9bb23ec6">

   * Export a Zephyr CMake package. This allows CMake to automatically load boilerplate code required for building Zephyr applications
  
        `west zephyr-export`

        ![Windows_west_export](https://github.com/renesas/zephyr/assets/128015361/d98aba52-863d-4b3a-8c0c-b44775172c9b)

   * Install additional Python dependencies 

        `pip3 install -r %HOMEPATH%\zephyrproject\zephyr\scripts\requirements.txt`
  
# 5. Install the Zephyr SDK

   * Download Zephyr SDK bundle

        _Note: Support from SDKv0.16.6 only_

        `cd %HOMEPATH%`

        `wget 
https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.6/zephyr-sdk-0.16.6_windows-x86_64.7z`

        <img width="675" alt="Windows_SDK_2" src="https://github.com/renesas/zephyr/assets/128015361/6eb7a6c3-9fa5-489f-9890-ed95e6f45dea">


   * Extract the Zephyr SDK bundle archive:

        `7z x zephyr-sdk-0.16.6_windows-x86_64.7z`

        <img width="674" alt="Window_SDK_Success" src="https://github.com/renesas/zephyr/assets/128015361/99fefa14-de9f-44e9-a31e-d60a0fca8d51">

   * Run the Zephyr SDK bundle setup script:

        `cd zephyr-sdk-0.16.6`

        `setup.cmd`

        <img width="673" alt="Window_SDK_Success_2" src="https://github.com/renesas/zephyr/assets/128015361/b9549d92-2b8c-4107-bc93-2ba3c6202405">

# 6. Build the Blinky Sample

   * For EK-RA8M1

        `cd %HOMEPATH%\zephyrproject\zephyr`

        `west build -p always -b ek_ra8m1 samples\basic\blinky`

        <img width="675" alt="Windows_build1" src="https://github.com/renesas/zephyr/assets/128015361/d8144b63-4341-4b34-a772-2ff807bbe6d6">

        <img width="675" alt="Windows_build2" src="https://github.com/renesas/zephyr/assets/128015361/e8bb31e9-a26d-4972-9de4-eb8c8f03dbec">

        Output: zephyrproject/zephyr/build/zephyr/zephyr.elf

   * For EK-RA8D1

        `cd %HOMEPATH%\zephyrproject\zephyr`

        `west build -p always -b ek_ra8d1 samples\basic\blinky`

   * For MCK-RA8T1

        `cd %HOMEPATH%\zephyrproject\zephyr`

        `west build -p always -b mck_ra8t1 samples\basic\blinky`

# 7. Flash the Sample

   `west flash`

   ![west_flash](https://github.com/renesas/zephyr/assets/128015361/73d5605e-011b-4b9a-977e-db24dad48160)

   * Note: It is required to install SEGGER JLink (https://www.segger.com/) for west flash. And make sure installed folder is on your %PATH% environment variable

        ![PATH_update_for_JLink](https://github.com/renesas/zephyr/assets/128015361/f715d435-0920-44b3-b994-1cf6c8e6b53b)

   * Refer Hardware connection before flash image.

# 8 Troubleshooting

   * Cannot init project, FATAL ERROR: already initialized
```conf
> west init -m https://github.com/renesas/zephyr.git --mr ra8-support-PR1.3 zephyrproject
=== Initializing in C:\Users\<username>\zephyrproject
FATAL ERROR: already initialized in C:\Users\<username>\zephyrproject, aborting.
```

zephyrproject directory already exist. Need to remove directory "C:\Users\<username>\zephyrproject" then re-run for successful initialization.

   * Dependencies are not recognized as an internal or external command, operable program or batch file. Recheck %PATH% environment variable and ensure installed folders for dependencies

   For example,

   ```'wget' is not recognized as an internal or external command, operable program or batch file.```

   Please recheck %PATH% environment variable and ensure installed folder for wget.

   ![PATH_wget](https://github.com/renesas/zephyr/assets/128015361/2e36315f-11fa-44ee-ae6f-68a0b986b736)

   * Fail when west init or update due to network quality

      * Fail when "west init"

          <img width="676" alt="Windows_issue1" src="https://github.com/renesas/zephyr/assets/128015361/f49b3a11-3073-42e9-a48e-61ef24641fb9">

          In this case, please check connection, then remove "zephyrproject" folder and try again.

      * Fail when "west update"

          <img width="674" alt="Windows_west_update_error" src="https://github.com/renesas/zephyr/assets/128015361/b4ac9c22-cf76-4a7d-b55a-0c4a6abb6850">

          Please check connection, then try again.

   * How to update for %PATH%

      * Open a cmd.exe terminal window as a regular user, setx for PATH. For example, update PATH for JLink

          ```setx PATH "C:\Users\thaoluong\SEGGER\JLink_V794l"```

          Note: Setting is only available when re-open for cmd.exe terminal.

          <img width="677" alt="Setx_PATH_for_JLink" src="https://github.com/renesas/zephyr/assets/128015361/aa77f0fe-a30c-4beb-ae2f-a3fc8bbbc0d8">

      * Close cmd.exe terminal window

      * Re-open cmd.exe terminal window and check for PATH update

          ```echo %PATH%```

          ![PATH_update_for_JLink](https://github.com/renesas/zephyr/assets/128015361/f715d435-0920-44b3-b994-1cf6c8e6b53b)
          