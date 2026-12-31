PROJECT_ROOT := ../../..
SHORT_NAME := A
FULL_NAME := Apocalypse
APP_DEFINES := -DWND_TITLE=\"Apocalypse\" -DWND_WIDTH=960 -DWND_HEIGHT=720 -DFIELD_RATE=60 -DXPORT_AUDIO_VBLANK_QUEUE=1 -DMDEC_CUSTOM=1 -DXPORT_NATIVE_VAB=1 -DXPORT_NATIVE_SEQUENCE=1 -DXPORT_NATIVE_VM=1 -DXPORT_NATIVE_CD=1 -DXPORT_NATIVE_CALLBACK_BOOTSTRAP=1
WEB_PACKAGER_FLAGS := --include-str DATA/WDN9A.STR
APP_SOURCES := $(filter-out $(PROJECT_ROOT)/src/platform/%,$(wildcard \
	$(PROJECT_ROOT)/src/*.cpp \
	$(PROJECT_ROOT)/src/*/*.cpp \
	$(PROJECT_ROOT)/src/*/*/*.cpp \
	$(PROJECT_ROOT)/src/*.c \
	$(PROJECT_ROOT)/src/*/*.c \
	$(PROJECT_ROOT)/src/*/*/*.c))

include ../../../../xport/src/platform/web/Makefile
