all:
	cmake -B build
	cmake --build build | grep -v -i gmake
	mv ./build/MaoAgentC .

clean:
	rm -rf build/ ./MaoAgentC
