# Makefile for Lab 5 - Three Address Code

# Compiler
CC = gcc

# Files
LEX = icg.l
YACC = icg.y
EXE = icg.exe

# Targets
all: $(EXE)

# Compile executable
$(EXE): icg.tab.c lex.yy.c
	$(CC) icg.tab.c lex.yy.c -o $(EXE)

# Bison (Yacc) generate parser
icg.tab.c icg.tab.h: $(YACC)
	bison -d $(YACC)

# Flex generate lexer
lex.yy.c: $(LEX)
	flex $(LEX)

# Run program
run: $(EXE)
	./$(EXE)

# Clean temporary files
clean:
	del /Q icg.tab.c icg.tab.h lex.yy.c $(EXE)
