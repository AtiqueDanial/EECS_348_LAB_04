myProgram: main.o isOdd.o
	 gcc -o myProgram main.o isOdd.o

main.o: main.c isOdd.h
	 gcc -Wall -g -c main.c

isOdd.o: isOdd.c isOdd.h
	 gcc -Wall -g -c isOdd.c

.PHONY: hello clean

hello:
	 echo "Hello EECS 348"

clean:
	 rm -f main.o isOdd.o myProgram
