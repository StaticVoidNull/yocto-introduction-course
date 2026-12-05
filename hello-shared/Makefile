ifdef CROSS_COMPILE
    CC := $(CROSS_COMPILE)gcc
endif

LIB_NAME := message
LIB := lib$(LIB_NAME).so
LIB_HEADERS := message.h
LIB_SRCS := message.c
LIB_OBJS := $(LIB_SRCS:%.c=%.o)
LIB_FLAGS := -Wall -Wextra -O2 -fPIC

APP_NAME := hello
APP_SRCS := main.c
APP_OBJS := $(APP_SRCS:%.c=%.o)
APP_FLAGS := -Wall -Wextra -O2

.PHONY: all clean

all: $(APP_NAME) $(LIB)

$(LIB_OBJS): %.o: %.c $(LIB_HEADERS)
	$(CC) $(LIB_FLAGS) -c $< -o $@

$(APP_OBJS): %.o: %.c $(LIB_HEADERS)
	$(CC) $(APP_FLAGS) -c $< -o $@

$(LIB): $(LIB_OBJS)
	$(CC) -shared -o $@ $^

$(APP_NAME): $(APP_OBJS) $(LIB)
	$(CC) -o $@ $(APP_OBJS) -L. -l$(LIB_NAME) -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f $(LIB_OBJS) $(APP_OBJS) $(LIB) $(APP_NAME)
