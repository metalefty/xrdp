AUTOMAKE_OPTIONS = subdir-objects

EXTRA_DIST = \
    LICENSE

# '-x c' forces gcc to be used if we are using g++ for CI testing
AM_CFLAGS = -x c -std=c99 -Wall -Wextra -fpic

module_LTLIBRARIES = libtomlc17.la

libtomlc17_la_SOURCES = src/tomlc17.c src/tomlc17.h

libtomlc17_la_LDFLAGS = -version-info 1:0
