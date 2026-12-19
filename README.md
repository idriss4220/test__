python - <<'EOF'
import os, struct
FSID = bytes.fromhex("c5245ab05d5d4860b4247bad5d5f60c2")
MiB = 1 << 20
fd = os.open("/dev/nvme1n1", os.O_RDONLY)
size = os.lseek(fd, 0, os.SEEK_END)

def check(pos):
    try:
        b = os.pread(fd, 4096, pos)
    except OSError:
        return None
    if len(b) < 300 or b[64:72] != b"_BHRfS_M" or b[32:48] != FSID:
        return None
    return struct.unpack_from("<QQ", b, 201)  # devid, total_bytes

for start in range(0, size, MiB):
    for kind, rel in (("primaire", 65536), ("miroir", 64 * MiB)):
        r = check(start + rel)
        if r:
            print(f"{kind}: start={start} devid={r[0]} total_bytes={r[1]}")
EOF
