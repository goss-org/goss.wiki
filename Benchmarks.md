# Benchmarks

Sample benchmark on my laptop.

Hardware:
* laptop: [MSI-GT683DXR](http://www.amazon.com/MSI-GT683DXR-423US-15-6-Inch-Gaming-Laptop/dp/B005F3TMWE)
* storage: [Crucial M4 ssd](http://www.newegg.com/Product/Product.aspx?Item=N82E16820148443)

Used the following script to generate the goss.json file [goss_generate_bench.sh](https://gist.github.com/aelsabbahy/29fb2772001688be3285), which adds the following tests:
* 100 files/dirs from /etc/
* All users in /etc/passwd
* All groups in /etc/groups
* Ports 1-100 for tcp and tcp6
* 20 rpms

## Results

```bash
# With warm FS cache the results are near instantaneous
$ time goss validate --format nagios
GOSS OK - Count: 929, Failed: 0, Duration: 0.078s

real    0m0.086s
user    0m0.178s
sys     0m0.159s


# Performance after dropping fs cache
$ sync && echo 3 > /proc/sys/vm/drop_caches
$ time goss validate --format nagios
GOSS OK - Count: 929, Failed: 0, Duration: 2.053s

real    0m2.091s
user    0m0.198s
sys     0m0.264s
```