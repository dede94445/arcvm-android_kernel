
<h1>Sources for building arcvm android kernel 5.10.252 AArch64 with KernelSU</h1>

<h2>Prerequisites</h2>

<p>Unlock developer mode in chromebook aarch64 and install packages in crostini penguin environment using:</p>
<pre>

apt install -y make gcc perl bc bison flex file libssl-dev libelf-dev zstd cpio lld llvm clang build-essential
</pre>

<h2>Build instructions</h2>

<p>Clone this branch and run the following command:</p>

<pre>
make O=./out CC=clang LLVM=1 LLVM_IAS=1 ARCH=arm64 LOCALVERSION=-arcvm_android -j$(nproc) arcvm_android_defconfig
make O=./out CC=clang LLVM=1 LLVM_IAS=1 ARCH=arm64 LOCALVERSION=-arcvm_android -j$(nproc)
</pre>

<h2>Copy image file</h2>
<pre>
from source path:  ./out/arch/arm64/boot/Image 
to chromeos rootfs: /opt/google/android/vms/vmlinux
</pre>