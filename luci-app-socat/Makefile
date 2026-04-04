# This is free software, licensed under the GNU General Public License v3.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-socat
PKG_VERSION:=20260403
PKG_RELEASE:=1

PKG_MAINTAINER:=wangfurao<furaowang@163.com>

LUCI_TITLE:=LuCI support for Socat
LUCI_DEPENDS:=+socat +luci +luci-compat
LUCI_PKGARCH:=all

define Package/$(PKG_NAME)/conffiles
/etc/config/socat
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
