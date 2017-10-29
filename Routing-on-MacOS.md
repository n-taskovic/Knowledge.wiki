### Example 1

```
sudo route -n delete 192.168.42.0/24 192.168.0.18
sudo route -n add 192.168.42.0/24 192.168.1.18
```

### Example 2

```
sudo route -n add 192.168.42.0/24 10.200.1.32
sudo route -n delete 192.168.42.0/24 10.200.1.32
```