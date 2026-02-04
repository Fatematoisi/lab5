# Makefile for Lab 5 - Math Functions TAC Generator

# Compiler
CC = gcc

# Files
LEX = icg.l
YACC = icg.y
EXE = icg.exe

# Default target
all: $(EXE)

# Compile executable
$(EXE): icg.tab.c lex.yy.c
	$(CC) icg.tab.c lex.yy.c -o $(EXE)

# Bison parser
icg.tab.c icg.tab.h: $(YACC)
	bison -d $(YACC)

# Flex lexer
lex.yy.c: $(LEX)
	flex $(LEX)

# Run program
run: $(EXE)
	./$(EXE)

# Run and save output
output: $(EXE)
	./$(EXE) > output.txt

# Clean temporary files
clean:
	del /Q icg.tab.c icg.tab.h lex.yy.c $(EXE) output.txt
