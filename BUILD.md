mkdir -p build
(
cd build
cmake .. -DENABLE_RUBY=OFF -DENABLE_PHP=OFF -DENABLE_SPELL=OFF -DCMAKE_INSTALL_PREFIX=$HOME/weechat \
&& make && make install
)
