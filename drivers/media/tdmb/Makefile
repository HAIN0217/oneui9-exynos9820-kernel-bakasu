#
# Makefile for TDMB Device Drivers. (단일 모듈 합본 - fc8080/SPI)
#

ccflags-y += -Idrivers/media/tdmb
ccflags-$(CONFIG_TDMB_FC8080) += -Idrivers/media/tdmb/fc8080
# 순정 벤더 코드의 옛 문법 경고를 오류로 취급하지 않음
ccflags-y += -Wno-error -Wno-strict-prototypes -Wno-unused-function -Wno-unused-variable

obj-$(CONFIG_TDMB) += tdmbdrv.o

# 핵심
tdmbdrv-y := tdmb.o tdmb_data.o

# FC8080 칩 포트 + 인터페이스
tdmbdrv-$(CONFIG_TDMB_FC8080) += tdmb_port_fc8080.o
tdmbdrv-$(CONFIG_TDMB_SPI)    += tdmb_spi.o

# FC8080 코어 오브젝트
tdmbdrv-$(CONFIG_TDMB_FC8080) += \
	fc8080/bbm.o \
	fc8080/dmbdrv_wrap_fc8080.o \
	fc8080/fc8080_bb.o \
	fc8080/fc8080_isr.o \
	fc8080/fc8080_tun.o \
	fc8080/fci_hal.o \
	fc8080/fci_hpi.o \
	fc8080/fci_oal.o \
	fc8080/fci_tun.o \
	fc8080/fic.o \
	fc8080/ficdecoder.o
tdmbdrv-$(CONFIG_TDMB_SPI)    += fc8080/fc8080_spi.o
