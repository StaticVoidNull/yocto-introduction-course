CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc
READELF := $(CROSS_COMPILE)readelf

CFLAGS ?= -O2 -g
WARNINGS := -Wall -Wextra -Wpedantic

LIB_NAME := message
LIB := lib$(LIB_NAME).so
LIB_HEADERS := message.h
LIB_SRCS := message.c
LIB_OBJS := $(LIB_SRCS:%.c=%.o)

APP_NAME := hello
APP_SRCS := main.c
APP_OBJS := $(APP_SRCS:%.c=%.o)

.PHONY: all inspect clean

all: $(APP_NAME) $(LIB)

$(LIB_OBJS): %.o: %.c $(LIB_HEADERS)
	$(CC) $(CFLAGS) $(WARNINGS) -fPIC -c $< -o $@

$(APP_OBJS): %.o: %.c $(LIB_HEADERS)
	$(CC) $(CFLAGS) $(WARNINGS) -c $< -o $@

$(LIB): $(LIB_OBJS)
	$(CC) -shared -o $@ $^

$(APP_NAME): $(APP_OBJS) $(LIB)
	$(CC) -o $@ $(APP_OBJS) -L. -l$(LIB_NAME) -Wl,-rpath,'$$ORIGIN'

inspect: all
	file $(APP_NAME) $(LIB)
	$(READELF) -d $(APP_NAME)

clean:
	rm -f $(LIB_OBJS) $(APP_OBJS) $(LIB) $(APP_NAME)
