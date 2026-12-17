include $(TOPDIR)/rules.mk

PKG_NAME:=dnspbr
PKG_VERSION:=2.2.3
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/postmdk/ldnspbr.git
PKG_SOURCE_VERSION:=e7ad4972954eb5457a206438579d6f2053239f6667579803e02659ec9b67a485
PKG_MIRROR_HASH:=skip

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

PKG_LICENSE:=MIT
PKG_MAINTAINER:=postmdk

include $(INCLUDE_DIR)/package.mk

define Package/dnspbr
	SECTION:=net
	CATEGORY:=Network
	TITLE:=DNS-based policy routing helper
	DEPENDS:=+libstdcpp +libpthread +nftables
endef

define Build/Compile
	$(MAKE) ENABLE_OUTPUT=1 \
		-C $(PKG_BUILD_DIR) \
		CXX="$(TARGET_CXX)" \
		CXXFLAGS="$(TARGET_CXXFLAGS) -std=c++17 -O2 -DVERSION=\\\"$(PKG_VERSION)\\\"" \
		LDFLAGS="$(TARGET_LDFLAGS) -lnftables -pthread"
endef

define Package/dnspbr/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bin/dnspbr $(1)/usr/bin/dnspbr

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/dnspbr.init $(1)/etc/init.d/dnspbr

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/dnspbr.config $(1)/etc/config/dnspbr
endef

$(eval $(call BuildPackage,dnspbr))
