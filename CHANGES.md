# Documentation Changes — 2026-11-01 09:02 UTC

> Summary of changes detected in this run compared to the
> previous committed version. Shows added, removed, and
> modified entries in each documentation index.

---

## Changes in `ucode-docs/llms.txt`

```diff
diff --git a/ucode-docs/llms.txt b/ucode-docs/llms.txt
index a13862c..758720f 100644
--- a/ucode-docs/llms.txt
+++ b/ucode-docs/llms.txt
@@ -1,7 +1,7 @@
 # ucode Documentation Index
-# Source: https://github.com/jow-/ucode (commit: cef095d)
+# Source: https://github.com/jow-/ucode (commit: a2c42ea)
 # Live docs: https://ucode.mein.io/
-# Generated: 2026-10-01 08:40 UTC
+# Generated: 2026-11-01 09:00 UTC
 #
 # ucode is a tiny ECMAScript-like scripting language for OpenWrt.
 # Provides bindings for ubus, uci, uloop, netlink, and other OpenWrt APIs.
@@ -20,6 +20,7 @@
 - [ucode-module-io.md](/ucode-docs/ucode-module-io.md): ucode `io` module — 1 documented members
 - [ucode-module-log.md](/ucode-docs/ucode-module-log.md): ucode `log` module — 1 documented members
 - [ucode-module-math.md](/ucode-docs/ucode-module-math.md): ucode `math` module — 1 documented members
+- [ucode-module-netaddr.md](/ucode-docs/ucode-module-netaddr.md): ucode `netaddr` module — 1 documented members
 - [ucode-module-nl80211.md](/ucode-docs/ucode-module-nl80211.md): ucode `nl80211` module — 1 documented members
 - [ucode-module-resolv.md](/ucode-docs/ucode-module-resolv.md): ucode `resolv` module — 1 documented members
 - [ucode-module-rtnl.md](/ucode-docs/ucode-module-rtnl.md): ucode `rtnl` module — 1 documented members
```

## Changes in `luci-docs/llms.txt`

```diff
diff --git a/luci-docs/llms.txt b/luci-docs/llms.txt
index fa75b4f..fe6687f 100644
--- a/luci-docs/llms.txt
+++ b/luci-docs/llms.txt
@@ -1,7 +1,7 @@
 # LuCI JS API Documentation Index
-# Source: https://github.com/openwrt/luci (commit: 32775cf)
+# Source: https://github.com/openwrt/luci (commit: 5599f42)
 # Live docs: https://openwrt.github.io/luci/jsapi/
-# Generated: 2026-10-01 08:41 UTC
+# Generated: 2026-11-01 09:00 UTC
 #
 # LuCI is the OpenWrt web configuration interface.
 # This index covers its complete client-side JavaScript API.
```

## Changes in `openwrt-buildroot-docs/llms.txt`

```diff
diff --git a/openwrt-buildroot-docs/llms.txt b/openwrt-buildroot-docs/llms.txt
index 5764001..6578a60 100644
--- a/openwrt-buildroot-docs/llms.txt
+++ b/openwrt-buildroot-docs/llms.txt
@@ -1,6 +1,6 @@
 # OpenWrt Buildroot Documentation Index
-# Source: https://github.com/openwrt/openwrt (commit: c1b3943)
-# Generated: 2026-10-01 08:41 UTC
+# Source: https://github.com/openwrt/openwrt (commit: 291615b)
+# Generated: 2026-11-01 09:02 UTC
 #
 # Package metadata and README files from the OpenWrt buildroot.
 #
@@ -8,8 +8,8 @@
 
 - [openwrt-buildroot-boot.md](/openwrt-buildroot-docs/openwrt-buildroot-boot.md): OpenWrt buildroot `boot` — 49 packages
 - [openwrt-buildroot-firmware.md](/openwrt-buildroot-docs/openwrt-buildroot-firmware.md): OpenWrt buildroot `firmware` — 16 packages
-- [openwrt-buildroot-kernel.md](/openwrt-buildroot-docs/openwrt-buildroot-kernel.md): OpenWrt buildroot `kernel` — 28 packages
-- [openwrt-buildroot-libs.md](/openwrt-buildroot-docs/openwrt-buildroot-libs.md): OpenWrt buildroot `libs` — 47 packages
+- [openwrt-buildroot-kernel.md](/openwrt-buildroot-docs/openwrt-buildroot-kernel.md): OpenWrt buildroot `kernel` — 27 packages
+- [openwrt-buildroot-libs.md](/openwrt-buildroot-docs/openwrt-buildroot-libs.md): OpenWrt buildroot `libs` — 49 packages
 - [openwrt-buildroot-system.md](/openwrt-buildroot-docs/openwrt-buildroot-system.md): OpenWrt buildroot `system` — 21 packages
 - [openwrt-buildroot-utils.md](/openwrt-buildroot-docs/openwrt-buildroot-utils.md): OpenWrt buildroot `utils` — 49 packages
-- [openwrt-buildroot-include-mk.md](/openwrt-buildroot-docs/openwrt-buildroot-include-mk.md): Build system .mk files — 32 documented
+- [openwrt-buildroot-include-mk.md](/openwrt-buildroot-docs/openwrt-buildroot-include-mk.md): Build system .mk files — 35 documented
```

## Changes in `openwrt-examples/llms.txt`

```diff
diff --git a/openwrt-examples/llms.txt b/openwrt-examples/llms.txt
index cd96877..1a87003 100644
--- a/openwrt-examples/llms.txt
+++ b/openwrt-examples/llms.txt
@@ -1,6 +1,6 @@
 # OpenWrt Curated LuCI Application Examples
 # Source: https://github.com/openwrt/luci/tree/master/applications
-# Generated: 2026-10-01 08:41 UTC from LuCI commit 32775cf
+# Generated: 2026-11-01 09:02 UTC from LuCI commit 5599f42
 #
 # Four apps selected for distinct pedagogical value. Together they cover the
 # full range of modern LuCI development patterns. All files are raw upstream
@@ -21,9 +21,10 @@
 ## luci-app-example
 # Pattern: Hello world / baseline — minimum viable app; ucode<->JS bridge, ACL, UCI form, rpcd scaffolding
 # Source: https://github.com/openwrt/luci/tree/master/applications/luci-app-example
-# Files: 1 .uc (ucode backend), 5 .js (JavaScript frontend)
+# Files: 1 .uc (ucode backend), 6 .js (JavaScript frontend)
 #
 # File tree:
+#   [js]     htdocs/luci-static/resources/view/example/file-jsonmap.js
 #   [js]     htdocs/luci-static/resources/view/example/form.js
 #   [js]     htdocs/luci-static/resources/view/example/htmlview.js
 #   [js]     htdocs/luci-static/resources/view/example/rpc-jsonmap-tablesection.js
@@ -31,6 +32,7 @@
 #   [js]     htdocs/luci-static/resources/view/example/rpc.js
 #   [ucode]  root/usr/share/rpcd/ucode/example.uc
 #
+- [luci-app-example/htdocs/luci-static/resources/view/example/file-jsonmap.js](/luci-app-example/htdocs/luci-static/resources/view/example/file-jsonmap.js): luci-app-example — JavaScript frontend
 - [luci-app-example/htdocs/luci-static/resources/view/example/form.js](/luci-app-example/htdocs/luci-static/resources/view/example/form.js): luci-app-example — JavaScript frontend
 - [luci-app-example/htdocs/luci-static/resources/view/example/htmlview.js](/luci-app-example/htdocs/luci-static/resources/view/example/htmlview.js): luci-app-example — JavaScript frontend
 - [luci-app-example/htdocs/luci-static/resources/view/example/rpc-jsonmap-tablesection.js](/luci-app-example/htdocs/luci-static/resources/view/example/rpc-jsonmap-tablesection.js): luci-app-example — JavaScript frontend
```

