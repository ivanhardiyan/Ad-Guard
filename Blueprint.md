# SYSTEM PROMPT / PROJECT BLUEPRINT: AdGuard-X (Global Android Ad-Blocker)

## 1. PROJECT OVERVIEW
**Project Name:** AdGuard-X
**Target Platform:** Android (Native Kotlin)
**Distribution:** Sideload / Third-party Store (Non-Google Play)
**Core Functionality:** System-wide Ad, Tracker, and Malware blocking using a Local VPN Service and DNS Sinkhole mechanism. No root access required.

## 2. ARCHITECTURE & WORKFLOW

1.  **VpnService:** App creates a local VPN tunnel.
2.  **Traffic Interception:** Only DNS traffic (UDP Port 53) is routed through the tunnel. All other traffic goes through the regular network directly to save battery and maintain speed.
3.  **DNS Parsing:** App reads the DNS request.
4.  **Filtering Logic:**
    * If the requested domain exists in the local Blocklist Database -> Return a spoofed DNS response with IP `0.0.0.0` (NXDOMAIN).
    * If the domain is NOT in the database -> Forward the request to a real upstream DNS (e.g., `1.1.1.1` or `8.8.8.8`), get the real IP, and return it to the requesting app.

## 3. PROJECT SETUP & DEPENDENCIES
**Language:** Kotlin
**Min SDK:** 24 (Android 7.0)
**Target SDK:** 34 (Android 14)

**Required Dependencies (build.gradle.kts):**
* AndroidX Core & Appcompat
* Room Database (for storing millions of blocked domains efficiently)
* Coroutines & Flow (for async database queries and background tasks)
* Retrofit / OkHttp (for downloading host files)

## 4. MANIFEST CONFIGURATION (AndroidManifest.xml)
**Permissions Required:**
* `android.permission.INTERNET`
* `android.permission.ACCESS_NETWORK_STATE`
* `android.permission.FOREGROUND_SERVICE`
* `android.permission.FOREGROUND_SERVICE_SPECIAL_USE` (For Android 14+ VPN services)

**Service Declaration:**
Declare the VPN Service and ensure it requires the `BIND_VPN_SERVICE` permission so only the system can bind to it.

## 5. DATABASE DESIGN (Room SQLite)
The database must be optimized for ultra-fast reading.
* **Entity (`HostEntity`):**
    * `id` (PrimaryKey, AutoGenerate)
    * `domain` (String, Indexed for fast exact-match lookup)
* **DAO (`HostDao`):**
    * `insertHosts(hosts: List<HostEntity>)`
    * `clearAll()`
    * `isDomainBlocked(domain: String): Boolean` -> Must be a fast query: `SELECT EXISTS(SELECT 1 FROM HostEntity WHERE domain = :domain LIMIT 1)`

## 6. CORE LOGIC IMPLEMENTATION

### A. AdBlockVpnService (Extends VpnService)
* **Initialization:** Build the VPN interface.
    * `addAddress("10.0.0.2", 32)`
    * `addRoute("0.0.0.0", 0)`
    * `addDnsServer("1.1.1.1")`
* **File Descriptor:** Get the `ParcelFileDescriptor` from `builder.establish()`.
* **Packet Handling Thread:** A continuous background thread (using Coroutines or standard Thread) that reads raw IP/UDP packets from the File Descriptor using `FileInputStream`.

### B. DNS Resolver & Packet Parser
* **Parse UDP:** Extract the DNS query payload from the raw IP packet.
* **Extract Domain:** Read the domain name being queried.
* **Check Database:** Call `HostDao.isDomainBlocked(domain)`.
* **Construct Response:**
    * If blocked: Construct a raw DNS response packet indicating `0.0.0.0` and write it back to the `FileOutputStream` of the VPN interface.
    * If allowed: Forward the raw UDP packet to the upstream DNS (`1.1.1.1:53`) using a standard `DatagramSocket`, wait for the response, and write it back to the VPN interface.

### C. Background Updater Worker
* Use `WorkManager` to schedule a weekly background task.
* **Source:** Download standard host files (e.g., StevenBlack's unified hosts).
* **Processing:** Parse the text file line by line, ignore comments `#`, extract the domain after `0.0.0.0`, and bulk insert into the Room Database.

## 7. UI/UX DESIGN (Frontend)
Use XML or Jetpack Compose.
* **Main Screen:**
    * A large prominent circular toggle button (Power Icon).
    * Status Text: "Protection is ON" / "Protection is OFF".
    * Statistics Cards: "Domains Blocked Today" (Fetch from a simple SharedPreferences counter).
* **Settings Screen:**
    * "Update Filters": Button to manually trigger the `WorkManager` download task.
    * "Whitelist Apps": Use `PackageManager` to get installed apps. Allow user to select apps to bypass the VPN (Use `builder.addDisallowedApplication(packageName)` in the VPN setup).

## 8. ERROR HANDLING & OPTIMIZATION
* **Battery Saver:** Ensure the packet parsing thread sleeps or blocks efficiently when there is no traffic. Do not use busy-waiting loops.
* **Memory Management:** Avoid creating new byte arrays `byte[]` for every single packet. Re-use a single byte array buffer to prevent Garbage Collection (GC) thrashing which causes lag.
* **Foreground Notification:** The VPN service MUST display a persistent notification to prevent the Android system from killing the service in the background.

## 9. BUILD INSTRUCTIONS FOR ANTIGRAVITY
1. Generate the Room Database boilerplate.
2. Generate the UI layout components.
3. Scaffold the `AdBlockVpnService` with the required packet reading/writing loops.
4. Implement the UDP socket forwarding for non-blocked domains.
5. Connect the UI toggle to `VpnService.prepare()` and `startService()`.