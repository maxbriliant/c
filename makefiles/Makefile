P = $(basename $(MAKECMDGOALS))$(if $(filter %.c,$(MAKECMDGOALS)),$(eval $(MAKECMDGOALS):: ; @$(MAKE) --no-print-directory $(basename $(MAKECMDGOALS))))
OBJECTS= 
CFLAGS = -g -Wall -Werror -O3 -include allheads.h
LDLIBS= -lgsl -lgslcblas -lm 
CC=c99 
$(P): $(OBJECTS)
