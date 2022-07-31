The OSv networking stack originates from FreeBSD as of circa 2013 but has since been heavily modified to implement Van Jacobson's "network channels" design, to reduce the number of locks and lock operations. For more theory and high-level design details please read the "Network Channels" chapter of the [OSv paper](https://www.usenix.org/system/files/conference/atc14/atc14-paper-kivity.pdf).

This Wiki instead, focuses on the code and where these design ideas are implemented. It still touches just a tip of "the iceberg" which is the code of the networking stack located mostly under the `bsd/` subtree.
# Slow Path vs Fast Path
One can see many references in the code to both "fast path" and "slow path". To understand both, one can start looking at this code in [`virtio-net`](https://github.com/cloudius-systems/osv/blob/1970fd6c40ce538e0d8d2fb03a6a2a60b8882829/drivers/virtio-net.cc#L542-L545)  driver (there is a similar code in the `vmxnet3` driver):
```c++
void net::receiver()
{
...
  bool fast_path = _ifn->if_classifier.post_packet(m_head);
  if (!fast_path) {
      (*_ifn->if_input)(_ifn, m_head);
  }
...
}
```
In essence, this code is called to process incoming data (RX) from the network card and it tries to "push" the resulting `mbuf` via the network channel (fast-path). If that fails it falls back to the `if_input` from the FreeBSD way of doing things.
# Top-down Direction
# Bottom-up Direction