How to use **PixNBT**

# How to include
As of [this commit](https://github.com/OfficialPixelBrush/pixnbt/tree/2f29247ab4ce958c63a1c5c7a29148cce3bd3e19) the library has been converted to a single header file library, similar to libraries like [`stb`](https://github.com/nothings/stb). As such, only two lines\* need to be added to add it to any project.

*\* PixNBT relies on a few C++ libraries and libdeflate.h. Please provide these or any compatible alternatives.*

```cmake
#define NBT_IMPLEMENTATION
#include "nbt.h"
```

This page will serve as a basic guide on how to use **PixNBT**.

A single tag is fairly easy to create, and all tags follow the same basic structure for creating.

# Rules of a tag
1. All tags require a name, though an empty string can be passed as well
2. All tags have a `Read` and `Write` function
3. All tags are `shared_ptr`
4. All numeric tags (`Byte`, `Short`, `Integer`, `Long`) are signed

# Creating a root tag
Lets create an initial root tag.
```cpp
auto root = std::make_shared<CompoundNbtTag>("");
```
```cpp
std::shared_ptr<CompoundNbtTag> root = std::make_shared<CompoundNbtTag>("");
```
Both of these ways of doing it are valid, though using `auto` is easier.

A root tag to attach other tags onto is always necessary, unless a file is only supposed to contain a singular tag, though this doesn't seem to be supported by any NBT Editor. Additionally, this root tag is usually a Compound tag.

# Creating a child tag
Another tag can be created in a similar fashion. Here are a few examples.
```cpp
auto seed = std::make_shared<LongNbtTag>("RandomSeed",8703966663084738725);
auto spawn = std::make_shared<IntNbtTag>("SpawnY", 64);
auto levelName = std::make_shared<StringNbtTag>("LevelName", "world");
auto thunderTime = std::make_shared<ByteNbtTag>("thunderTime", -97);
```

These tags can from there be attached to either a list or compound tag.
For example, we can put all of these tags onto the root tag as follows.
```cpp
root->Put(seed);
root->Put(spawn);
root->Put(levelName);
root->Put(thunderTime);
```

Alternatively, the tags can be created and directly put into the parent tag.
```cpp
root->Put(std::make_shared<LongNbtTag>("RandomSeed",8703966663084738725));
root->Put(std::make_shared<IntNbtTag>("SpawnY", 64));
root->Put(std::make_shared<StringNbtTag>("LevelName", "world"));
root->Put(std::make_shared<ByteNbtTag>("thunderTime", -97));
```

# Writing to a file
Tags all have a `Write` function built into them, which serializes their data into a passed binary stream.
```cpp
std::ostringstream buffer(std::ios::binary);
tag->Write(buffer, true);
```

A simplified way to do this is by using `NbtWrite`.
```cpp
std::ofstream writeFile("file.dat", std::ios::binary);
NbtWrite(writeFile, root);
writeFile.close();
```
To choose the compression format, use the provided Enums. `NBZ_GZIP`, `NBT_ZLIB` and `NBT_UNCOMPRESSED` are valid.
```cpp
std::ofstream writeFile("file.dat", std::ios::binary);
NbtWrite(writeFile, root, NBT_ZLIB);
writeFile.close();
```

This should create a file called `file.dat` which, when inspected with NBTExplorer, looks like this.

![image](https://github.com/user-attachments/assets/3a252f8b-a06e-497b-afe2-438de6380ea1)

# Reading from a file
Tags all have a `Read` function built into them, which serializes their data into a passed binary stream. For simplicity there's also `NbtRead`, which serves the same purpose as `NbtWrite`. By default `NbtRead` will assume a stream has been Gzip compressed.
```cpp
std::ifstream readFile("file.dat", std::ios::binary);
auto readRoot = NbtRead(readFile);
readFile.close();
```
To use another algorithm, pass the same Enum value.
```cpp
std::ifstream readFile("file.dat", std::ios::binary);
auto readRoot = NbtRead(readFile, NBT_ZLIB);
readFile.close();
```

From here you can check what data you've read by running `NbtPrintData` on the root tag.
```cpp
std::cout << *readRoot;
```
The result of this should look something like this.
```
(Compound) : 4
        (Long) RandomSeed: 8703966663084738725
        (Int) SpawnY: 64
        (String) LevelName: world (5)
        (Byte) thunderTime: -97
```

From here, Compound and List tags support searching for tags.
This can be done via
```cpp
auto root = std::dynamic_pointer_cast<CompoundNbtTag>(NbtReadFromFile(entryPath));
auto seed = std::dynamic_pointer_cast<LongNbtTag>(root->Get("RandomSeed"));
auto spawn = std::dynamic_pointer_cast<IntNbtTag>(root->Get("SpawnY"));
auto levelName = std::dynamic_pointer_cast<StringNbtTag>(root->Get("LevelName"));
auto thunderTime = std::dynamic_pointer_cast<ByteNbtTag>(root->Get("thunderTime"));
```

*Note: Since list tags do not store the name of an individual tag, an index is used instead, though this index is based on the order the list was written to.*
```cpp
// Get the players saved position
std::shared_ptr<ListNbtTag> posList = std::dynamic_pointer_cast<ListNbtTag>(root->Get("Pos"));
auto posTag01 = std::dynamic_pointer_cast<DoubleNbtTag>(posList->Get(0));
auto posTag02 = std::dynamic_pointer_cast<DoubleNbtTag>(posList->Get(1));
auto posTag03 = std::dynamic_pointer_cast<DoubleNbtTag>(posList->Get(2));
```

Alternatively, you can just get all contained Tags of the List.
```cpp
auto posListTags = posList->GetTags();
for (auto tag : posListTags) {
    std::cout << *tag << "\n";
}
```

# Retrieving tag data
Since tags are `shared_ptr`, one cannot get their contained data directly. Instead `GetData()` must be used.
```cpp
// This should print "world" to the console!
std::cout << levelName->GetData() << std::endl;
```