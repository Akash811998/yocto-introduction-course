CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -O2
OUTPUT_DIR = output
OBJECT_DIR = $(OUTPUT_DIR)/.obj
LDFLAGS = -L$(OUTPUT_DIR) -Wl,-rpath,'$$ORIGIN'
LDLIBS = -lmessage

TARGET = $(OUTPUT_DIR)/hello
LIB = $(OUTPUT_DIR)/libmessage.so
OBJECTS = $(OBJECT_DIR)/main.o $(OBJECT_DIR)/message.o

all: $(TARGET) $(LIB)

$(LIB): $(OBJECT_DIR)/message.o
	@mkdir -p $(@D)
	$(CC) -shared -o $@ $^

$(OBJECT_DIR)/message.o: message.c message.h
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

$(TARGET): $(OBJECT_DIR)/main.o $(LIB)
	@mkdir -p $(@D)
	$(CC) $(LDFLAGS) -o $@ $< $(LDLIBS)

$(OBJECT_DIR)/main.o: main.c message.h
	@mkdir -p $(@D)
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(TARGET) $(LIB) $(OBJECTS) $(OUTPUT_DIR)/main.o $(OUTPUT_DIR)/message.o build/main.o build/message.o
	if [ -d build ]; then rmdir build; fi

.PHONY: all clean

