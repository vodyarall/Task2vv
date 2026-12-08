Тема 1. 1-5 заданий
<img width="1458" height="725" alt="image" src="https://github.com/user-attachments/assets/3898cce1-4d8e-419a-b865-6548f394ac8c" />
<img width="1097" height="928" alt="image" src="https://github.com/user-attachments/assets/75207be3-ba01-4eb9-aa59-e4e7e0e87ee0" />
<img width="1166" height="943" alt="image" src="https://github.com/user-attachments/assets/b35d62d5-21cc-41ef-8603-cd8cfbeadaa3" />
<img width="1087" height="843" alt="image" src="https://github.com/user-attachments/assets/632de421-27d1-4de6-82f1-48c482fc85e6" />
<img width="1142" height="836" alt="image" src="https://github.com/user-attachments/assets/ecb97ba0-06a2-4987-91ab-8da8593b58c9" />

                                                                                                   
                                                                                                    CPU usage from 171ms to 21104ms later (2026-12-08 08:25:21.980 to 2026-12-08 08:25:42.912):
                                                                                                      127% 753/system_server: 89% user + 37% kernel / faults: 4625 minor 15 major
                                                                                                      67% 8887/com.example.govno: 46% user + 21% kernel / faults: 7875 minor 8 major
                                                                                                      69% 1404/com.android.systemui: 54% user + 15% kernel / faults: 748 minor 26 major
                                                                                                      47% 7866/com.google.android.gms: 36% user + 11% kernel / faults: 1424 minor
                                                                                                      32% 1719/com.google.android.apps.nexuslauncher: 24% user + 7.9% kernel / faults: 2492 minor 59 major
                                                                                                      28% 7422/com.android.vending: 10% user + 17% kernel / faults: 1699 minor 2371 major
                                                                                                      25% 6217/com.android.vending:background: 12% user + 13% kernel / faults: 358 minor 1065 major
                                                                                                      24% 5566/com.google.android.verifier: 8.2% user + 16% kernel / faults: 96 minor 252 major
                                                                                                      19% 2105/com.google.android.as: 16% user + 3.1% kernel / faults: 455 minor 3 major
                                                                                                      17% 8877/zygote64: 8.9% user + 9% kernel / faults: 1238 minor 25 major
                                                                                                    99% TOTAL: 56% user + 37% kernel + 0% iowait + 4.3% irq + 0.8% softirq
                                                                                                    CPU usage from 1861450ms to 1861450ms ago (1970-01-01 03:00:00.000 to 1970-01-01 03:00:00.000) with 0% awake:
                                                                                                    0% TOTAL: 0% user + 0% kernel
<img width="1737" height="505" alt="image" src="https://github.com/user-attachments/assets/b3a4c785-b44d-44bb-8ede-e779f283ead3" />


2026-12-08 09:12:30.166   753-1689  WindowOrga...Controller system_server                        E  Attempting to externally change a non-organized container: Task{c30070c #9 type=standard A=10235:com.example.govno}={handlePackageUpdate:false,} playercount=2 taskorg=android.window.ITaskOrganizer$Stub$Proxy@e2d0282
---------------------------- PROCESS STARTED (10896) for package com.example.govno ----------------------------
2026-12-08 09:12:35.211 10896-10896 nativeloader            com.example.govno                    D  Load libframework-connectivity-tiramisu-jni.so using APEX ns com_android_tethering for caller /apex/com.android.tethering/javalib/framework-connectivity-t.jar: ok
2026-12-08 09:12:35.544 10896-10896 re-initialized>         com.example.govno                    W  type=1400 audit(0.0:38): avc:  granted  { execute } for  path="/data/data/com.example.govno/code_cache/startup_agents/c8a90efe-agent.so" dev="dm-6" ino=565263 scontext=u:r:untrusted_app:s0:c235,c256,c512,c768 tcontext=u:object_r:app_data_file:s0:c235,c256,c512,c768 tclass=file app=com.example.govno
2026-12-08 09:12:35.556 10896-10896 nativeloader            com.example.govno                    D  Load /data/user/0/com.example.govno/code_cache/startup_agents/c8a90efe-agent.so using system ns (caller=<unknown>): ok
2026-12-08 09:12:35.610 10896-10896 m.example.govno         com.example.govno                    W  hiddenapi: DexFile /data/data/com.example.govno/code_cache/.studio/instruments-a36b9a4d.jar is in boot class path but is not in a known location
2026-12-08 09:12:35.695 10896-10896 m.example.govno         com.example.govno                    W  Redefining intrinsic method java.lang.Thread java.lang.Thread.currentThread(). This may cause the unexpected use of the original definition of java.lang.Thread java.lang.Thread.currentThread()in methods that have already been compiled.
2026-12-08 09:12:35.695 10896-10896 m.example.govno         com.example.govno                    W  Redefining intrinsic method boolean java.lang.Thread.interrupted(). This may cause the unexpected use of the original definition of boolean java.lang.Thread.interrupted()in methods that have already been compiled.
2026-12-08 09:12:35.840 10896-10896 CompatChangeReporter    com.example.govno                    D  Compat change id reported: 333566037; UID 10235; state: ENABLED
2026-12-08 09:12:37.228 10896-10896 nativeloader            com.example.govno                    D  Configuring clns-9 for other apk /data/app/~~tsDYgVYxN-FkP91p8piN5A==/com.example.govno-8o85UZnt6zZy3vWxl0SdmA==/base.apk. target_sdk_version=37, uses_libraries=, library_path=/data/app/~~tsDYgVYxN-FkP91p8piN5A==/com.example.govno-8o85UZnt6zZy3vWxl0SdmA==/lib/x86_64, permitted_path=/data:/mnt/expand:/data/user/0/com.example.govno
2026-12-08 09:12:37.324 10896-10896 GraphicsEnvironment     com.example.govno                    V  Currently set values for:
2026-12-08 09:12:37.324 10896-10896 GraphicsEnvironment     com.example.govno                    V    angle_gl_driver_selection_pkgs=[]
2026-12-08 09:12:37.324 10896-10896 GraphicsEnvironment     com.example.govno                    V    angle_gl_driver_selection_values=[]
2026-12-08 09:12:37.324 10896-10896 GraphicsEnvironment     com.example.govno                    V  com.example.govno is not listed in per-application setting
2026-12-08 09:12:37.329 10896-10896 GraphicsEnvironment     com.example.govno                    V  No special selections for ANGLE, returning default driver choice
2026-12-08 09:12:37.375 10896-10896 GraphicsEnvironment     com.example.govno                    V  Neither updatable production driver nor prerelease driver is supported.
2026-12-08 09:12:37.403 10896-10896 CompatChangeReporter    com.example.govno                    D  Compat change id reported: 407952621; UID 10235; state: ENABLED
2026-12-08 09:12:37.403 10896-10896 CompatChangeReporter    com.example.govno                    D  Compat change id reported: 419020719; UID 10235; state: ENABLED
2026-12-08 09:12:37.469 10896-10896 CompatChangeReporter    com.example.govno                    D  Compat change id reported: 458413887; UID 10235; state: ENABLED
2026-12-08 09:12:37.484 10896-10909 DisplayManager          com.example.govno                    I  Choreographer implicitly registered for the refresh rate.
2026-12-08 09:12:37.596 10896-10896 DesktopExperienceFlags  com.example.govno                    D  Toggle override initialized to: false
2026-12-08 09:12:37.617 10896-10896 AppCompatDelegate       com.example.govno                    D  Checking for metadata for AppLocalesMetadataHolderService : Service not found
2026-12-08 09:12:37.790 10896-10909 GFXSTREAM               com.example.govno                    I  [eglDisplay.cpp(297)] Opening libGLESv1_CM_emulation.so
2026-12-08 09:12:37.795 10896-10909 GFXSTREAM               com.example.govno                    I  [eglDisplay.cpp(297)] Opening libGLESv2_emulation.so
2026-12-08 09:12:37.845 10896-10909 libc                    com.example.govno                    W  Access denied finding property "vendor.mesa.virtgpu.kumquat"
2026-12-08 09:12:37.875 10896-10896 m.example.govno         com.example.govno                    I  hiddenapi: Accessing hidden method Landroid/view/ViewGroup;->makeOptionalFitsSystemWindows()V (runtime_flags=0, domain=platform, api=unsupported) from Landroidx/appcompat/widget/ViewUtils; (domain=app, TargetSdkVersion=37) using reflection: allowed
2026-12-08 09:12:37.917 10896-10896 System.out              com.example.govno                    I  ЗАДАНИЕ 1:
2026-12-08 09:12:37.918 10896-10896 System.out              com.example.govno                    I  200.0 px
2026-12-08 09:12:37.919 10896-10896 System.out              com.example.govno                    I  
2026-12-08 09:12:37.919 10896-10896 System.out              com.example.govno                    I  ЗАДАНИЕ 2:
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  Часы: 1
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  Минуты: 1
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  Секунды: 5
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  ЗАДАНИЕ 3:
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  10.0 часов
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  
2026-12-08 09:12:37.920 10896-10896 System.out              com.example.govno                    I  ЗАДАНИЕ 4:
2026-12-08 09:12:37.921 10896-10896 System.out              com.example.govno                    I  true
2026-12-08 09:12:37.921 10896-10896 System.out              com.example.govno                    I  
2026-12-08 09:12:37.921 10896-10896 System.out              com.example.govno                    I  ЗАДАНИЕ 5:
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Камера: true
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Камера после удаления: false
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  ========== ТЕМА 2 ==========
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Задание 6:
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  PORTRAIT
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Задание 7:
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Успешный ответ
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Задание 8:
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  [1, 2, 4, 8, 16]
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Задание 9:
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Сообщение ID: 10
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Сообщение ID: 20
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Сообщение ID: 30
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Задание 10:
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Количество попыток: 2
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  true
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  ========== ТЕМА 3 ==========
2026-12-08 09:12:37.922 10896-10896 System.out              com.example.govno                    I  Задание 11:
2026-12-08 09:12:37.925 10896-10896 System.out              com.example.govno                    I  hello java
2026-12-08 09:12:37.926 10896-10896 System.out              com.example.govno                    I  Задание 12:
2026-12-08 09:12:37.926 10896-10896 System.out              com.example.govno                    I  [Мария, Иван, Анна]
2026-12-08 09:12:37.926 10896-10896 System.out              com.example.govno                    I  Задание 13:
2026-12-08 09:12:37.932 10896-10896 System.out              com.example.govno                    I  **** **** **** 3456
2026-12-08 09:12:37.932 10896-10896 System.out              com.example.govno                    I  Задание 14:
2026-12-08 09:12:37.932 10896-10896 System.out              com.example.govno                    I  5.5
2026-12-08 09:12:37.932 10896-10896 System.out              com.example.govno                    I  Задание 15:
2026-12-08 09:12:37.935 10896-10896 System.out              com.example.govno                    I  https://example.com/search?name=Ivan&city=Moscow
2026-12-08 09:12:37.951 10896-10909 HWUI                    com.example.govno                    W  Failed to choose config with EGL_SWAP_BEHAVIOR_PRESERVED, retrying without...
2026-12-08 09:12:37.951 10896-10909 HWUI                    com.example.govno                    W  Failed to initialize 101010-2 format, error = EGL_SUCCESS
2026-12-08 09:12:38.002 10896-10896 CompatChangeReporter    com.example.govno                    D  Compat change id reported: 418924588; UID 10235; state: ENABLED
2026-12-08 09:12:38.012 10896-10896 HWUI                    com.example.govno                    W  Unknown dataspace 0
2026-12-08 09:12:38.141 10896-10896 WindowOnBackDispatcher  com.example.govno                    D  setTopOnBackInvokedCallback (unwrapped): android.app.Activity$$ExternalSyntheticLambda0@5cc9606
2026-12-08 09:12:38.142 10896-10896 VRI[MainActivity]       com.example.govno                    D  WindowInsets changed: 1080x2400 statusBars:[0,63,0,0] navigationBars:[0,0,0,63] mandatorySystemGestures:[0,63,0,84] 
2026-12-08 09:12:38.153 10896-10913 libc                    com.example.govno                    W  Access denied finding property "vendor.mesa.virtgpu.kumquat"
2026-12-08 09:12:38.154 10896-10896 HWUI                    com.example.govno                    I  Using FreeType backend (prop=Auto)
2026-12-08 09:12:38.242 10896-10896 Surface                 com.example.govno                    I  Creating surface for consumer unnamed-10896-0 with slotExpansion=1 for 64 slots
2026-12-08 09:12:38.244 10896-10896 Surface                 com.example.govno                    I  Creating surface for consumer VRI[MainActivity]#0(BLAST Consumer)0 with slotExpansion=1 for 64 slots
2026-12-08 09:12:38.464 10896-10896 InsetsController        com.example.govno                    D  hide(ime())
2026-12-08 09:12:38.465 10896-10896 ImeTracker              com.example.govno                    I  com.example.govno:3afa4db1: onCancelled at PHASE_CLIENT_ALREADY_HIDDEN
2026-12-08 09:12:38.772 10896-10900 m.example.govno         com.example.govno                    I  Compiler allocated 5239KB to compile void android.view.ViewRootImpl.performTraversals(long)
2026-12-08 09:12:43.114 10896-10924 ProfileInstaller        com.example.govno                    D  Installing profile for com.example.govno

<img width="1786" height="555" alt="image" src="https://github.com/user-attachments/assets/9ca15d9f-c68d-42b5-b288-77658c40534e" />
<img width="1806" height="218" alt="image" src="https://github.com/user-attachments/assets/7add3f23-bffa-4b3d-877b-9020a60d5cb4" />

