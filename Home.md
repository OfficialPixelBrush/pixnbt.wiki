How to use **PixNBT**

# How to include
Due to how I wrote it, you'll need to add a few things to your `CMakeLists.txt`

```cmake
include_directories(
    "${PROJECT_SOURCE_DIR}/nbt"
    "${PROJECT_SOURCE_DIR}/"
)
```

```cmake
add_executable(
    "${PROJECT_SOURCE_DIR}/include/tags/tag.cpp
    "${PROJECT_SOURCE_DIR}/include/nbt.cpp
)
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
auto root = std::make_shared<CompoundTag>("");
```
```cpp
std::shared_ptr<CompoundTag> root = std::make_shared<CompoundTag>("");
```
Both of these ways of doing it are valid, though using `auto` is easier.

A root tag to attach other tags onto is always necessary, unless a file is only supposed to contain a singular tag, though this doesn't seem to be supported by any NBT Editor. Additionally, this root tag is usually a Compound tag.

# Creating a child tag
Another tag can be created in a similar fashion. Here are a few examples.
```cpp
auto seed = std::make_shared<LongTag>("RandomSeed",8703966663084738725);
auto spawn = std::make_shared<IntTag>("SpawnY", 64);
auto levelName = std::make_shared<StringTag>("LevelName", "world");
auto thunderTime = std::make_shared<ByteTag>("thunderTime", -97);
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
root->Put(std::make_shared<LongTag>("RandomSeed",8703966663084738725));
root->Put(std::make_shared<IntTag>("SpawnY", 64));
root->Put(std::make_shared<StringTag>("LevelName", "world"));
root->Put(std::make_shared<ByteTag>("thunderTime", -97));
```

# Writing to a file
Tags all have a `Write` function built into them, which serializes their data into a passed binary stream.
```cpp
std::ostringstream buffer(std::ios::binary);
tag->Write(buffer,true);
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
readRoot->NbtPrintData();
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
auto root = std::dynamic_pointer_cast<CompoundTag>(NbtReadFromFile(entryPath));
auto seed = std::dynamic_pointer_cast<LongTag>(root->Get("RandomSeed"));
auto spawn = std::dynamic_pointer_cast<IntTag>(root->Get("SpawnY"));
auto levelName = std::dynamic_pointer_cast<StringTag>(root->Get("LevelName"));
auto thunderTime = std::dynamic_pointer_cast<ByteTag>(root->Get("thunderTime"));
```

*Note: Since list tags do not store the name of an individual tag, an index is used instead, though this index is based on the order the list was written to.*
```cpp
// Get the players saved position
std::shared_ptr<ListTag> posList = std::dynamic_pointer_cast<ListTag>(root->Get("Pos"));
auto posTag01 = std::dynamic_pointer_cast<DoubleTag>(posList->Get(0));
auto posTag02 = std::dynamic_pointer_cast<DoubleTag>(posList->Get(1));
auto posTag03 = std::dynamic_pointer_cast<DoubleTag>(posList->Get(2));
```

Alternatively, you can just get all contained Tags of the List.
```cpp
auto posListTags = posList->GetTags();
for (auto tag : posListTags) {
    tag->NbtPrintData();
}
```

# Retrieving tag data
Since tags are `shared_ptr`, one cannot get their contained data directly. Instead `GetData()` must be used.
```cpp
// This should print "world" to the console!
std::cout << levelName->GetData() << std::endl;
```