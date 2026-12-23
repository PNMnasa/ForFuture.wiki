Welcome to the ForFuture wiki!

# Fix-bug log

## GitHub Actions checkout error (`couldn't find remote ref`)
- Repository uses the SHA-256 object format (64-char commit hashes).
- Updating `actions/checkout` from `v4` to `v7` resolved the CI/CD fetch error.
- **Note:** While SHA-256 may not be the direct root cause, keeping GitHub Actions updated is safer and generally more reliable, as newer versions tend to work more smoothly together than mixing older and newer tooling.

# Note
có nên dùng để giảm độ phức tạp phân tích cú pháp python không?
import keyword

print("Hard keywords:", keyword.kwlist)
print("Soft keywords:", keyword.softkwlist)
và
import sys
import pkgutil

def lay_danh_sach_lib():
    # 1. Các module có sẵn trong lõi Python (os, sys, time, math...)
    libs = set(sys.builtin_module_names)
    # 2. Các thư viện chuẩn & thư viện đã cài thêm (pip install...)
    for module in pkgutil.iter_modules():
        libs.add(module.name)
    # Lọc bỏ các module ẩn bắt đầu bằng "_" cho giống code người viết
    return [name for name in libs if not name.startswith("_")]

DANH_SACH_LIB = lay_danh_sach_lib()
print(f"Tìm thấy {len(DANH_SACH_LIB)} thư viện.")
