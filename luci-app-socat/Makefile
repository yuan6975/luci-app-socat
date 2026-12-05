# This is free software, licensed under the GNU General Public License v3.
#
# 修复：上游 git 里 root/etc/init.d/luci_socat 的 mode 是 100644，
# luci.mk 用 `cp -pR ./root/*` 打包，会把 0644 原样带进 ipk/apk，
# 装到固件后就是 -rw-r--r--，rc.common 起不来。
# 这里用 postinst 就地纠正：编进固件时改 $IPKG_INSTROOT，单独装包时改 /。
# 想彻底治本，仍建议对该文件执行 git update-index --chmod=+x。

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-socat
PKG_VERSION:=20260403
PKG_RELEASE:=2

PKG_MAINTAINER:=wangfurao<furaowang@163.com>

LUCI_TITLE:=LuCI support for Socat
LUCI_DEPENDS:=+socat +luci +luci-compat
LUCI_PKGARCH:=all

define Package/$(PKG_NAME)/conffiles
/etc/config/socat
endef

define Package/$(PKG_NAME)/postinst
#!/bin/sh
ROOT="$${IPKG_INSTROOT:-}"
chmod 0755 "$$ROOT/etc/init.d/luci_socat" 2>/dev/null
chmod 0755 "$$ROOT/etc/uci-defaults/luci-app-socat" 2>/dev/null
[ -n "$$ROOT" ] || {
	/etc/init.d/luci_socat enable 2>/dev/null
	/etc/init.d/luci_socat start 2>/dev/null
	rm -f /tmp/luci-indexcache.*
	rm -rf /tmp/luci-modulecache/
	/etc/init.d/rpcd reload 2>/dev/null
}
exit 0
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
