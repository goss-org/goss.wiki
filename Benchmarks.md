# Test data
Used the following script to generate the goss.json file [goss_generate_bench.sh](https://gist.github.com/aelsabbahy/29fb2772001688be3285), which adds the following tests:
* 100 files/dirs from /etc/
* All users in /etc/passwd
* All groups in /etc/groups
* Ports 1-100 for tcp and tcp6
* 20 rpms

# Results

## New Laptop
Sample benchmark on my laptop

### Hardware
* XPS 15 9550
* OS: Fedora 23
  * FS: xfs

### Results
```bash
$ time goss validate --format nagios
GOSS OK - Count: 1122, Failed: 0, Duration: 0.048s
goss validate --format nagios  0.10s user 0.10s system 382% cpu 0.054 total

# Performance after dropping fs cache 
$ sudo bash -c 'sync && echo 3 > /proc/sys/vm/drop_caches'
$ time goss validate --format nagios
GOSS OK - Count: 1122, Failed: 0, Duration: 0.069s
goss validate --format nagios  0.10s user 0.12s system 238% cpu 0.093 total

```

## Old Laptop
Sample benchmark on my laptop.

Hardware:
* laptop: [MSI-GT683DXR](http://www.amazon.com/MSI-GT683DXR-423US-15-6-Inch-Gaming-Laptop/dp/B005F3TMWE)
* storage: [Crucial M4 ssd](http://www.newegg.com/Product/Product.aspx?Item=N82E16820148443)
* OS: fedora 20


## Results

```bash
# With warm FS cache the results are near instantaneous
$ time goss validate --format nagios
GOSS OK - Count: 1049, Failed: 0, Duration: 0.080s

real    0m0.087s
user    0m0.189s
sys     0m0.152s


# Performance after dropping fs cache
$ sudo bash -c 'sync && echo 3 > /proc/sys/vm/drop_caches'
$ time goss validate --format nagios
GOSS OK - Count: 1049, Failed: 0, Duration: 2.249s

real    0m2.289s
user    0m0.195s
sys     0m0.288s
```
