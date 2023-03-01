# Welcome to the rust-discovery wiki!

installing rust on almalinux 8

```bash
# optional
sudo dnf check-update && sudo dnf update -y
sudo dnf install curl epel-release cmake gcc make -y
# end optional

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

we can check with `rustc -V`

Now we can create new rust project:

[rust docs](https://doc.rust-lang.org/edition-guide/editions/creating-a-new-project.html)

`cargo new p1`
