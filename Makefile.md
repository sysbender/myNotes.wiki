

# reference
makefiles but in english - https://www.youtube.com/watch?v=FfG-QqRK4cY

# makefiles in english


## built in functions

```
# change extension
$(SRCS: .c=.o)

# add path
$(addprefix build/, $(OBJS))

# conditional 
$(if ..) $(or ..) $(and ..)

$(foreach var, list, text)

# print variable without expanding it
$(value (VARIABLE))

# call shell and get output
$(shell ..)

# print message
$(error ..)
$(warning ..)
$(info ..)

```

## Rules
shell command to produce the target
these implicit rules build into Make for different file types
become obsolete very quickly by auto dependency tracking
```
# auto variable $@ is targets name; $< is first src file
%.o: %.c
    $(CC) -c $(CFLAGS) -o $@ $<
%.o: %.cpp
    $(CXX) -c $(CXXFLAGS) -o $@ $<
```

##Recipes

## automatic Dependency
gcc and clang have argument to create dependency file .d
 * -MT: name of the target
 * -MMD: list user header files
 * -MP: add phony targets
 * -MF: name of the file

the DEPFILES and include line must be the last lines in the file
if the source file is newer than dependency file, then build
```
DEPDIR = .deps
DEPFILES := $(SRCS:%.c=%(DEPDIR)/%.d)
DEPFLAGS = -MT $@ -MMD -MP -MF $(DEPDIR)/$*.d
%.o: %.c $(DEPDIR)/%.d | $(DEPDIR)
    $(CC) -c $(CFLAGS) $(DEPFLAGS) -o $@ $<



$(DEPDIR):
    @mkdir -p $(DEPDIR)

$(DEPFILES):
include $(wildcard $(DEPFILES))
```








