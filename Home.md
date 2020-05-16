## Client Usage

```cpp
#include <iostream>
#include <vector>
#include <netsi/client/client_network_manager.hpp>

void send(netsi::peer& peer) {
        std::string s("hello");
        std::vector<char> buffer(s.begin(), s.end());
        peer.send(buffer);
}

void receive(netsi::peer& peer) {
    while (peer.has_message()) {
        const std::vector<char> buffer = peer.pop_message();
        const std::string message(buffer.cbegin(), buffer.cend());
        std::cout << message << std::endl;
    }
}

int main() {
    netsi::client_network_manager cnm;
    netsi::endpoint init_endpoint = cnm.resolve("localhost", 1350);
    netsi::peer peer = cnm.create_peer(init_endpoint);
    cnm.run();

    while (1) {
        send(peer);
        receive(peer);
    }
}
```