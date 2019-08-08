## setIPFSFolderHash
POST：`https://rehentai.work/v1/upload/setIPFSFolderHash`

此端口用于上传 IPFS 文件夹的 Hash 信息。

Request Body:

|  參數名   | 必须   |  类型    |    说明    |
|:--------:|:----:|:---------:|:---------:|
| ipfs_hash | ✓  | String     |          |
| gid       |    | String     | 原ex站的gid  |
| id        |    | String     | 作品的Hash ID (24字符长)，可以通过 getDetail 这一API 获取到。 |

gid 和 id 必须提供一个以定位作品。

范例：

```javascript
{
  "ipfs_hash": "aaaaaaaaaa",
  "id" : "5d43fcd769ada8455ce26783"
}
```

Response：

code： 200

```javascript
{
  "success": True
}
```

## update_image_hash
POST：`https://rehentai.work/v1/upload/setIPFSFolderHash`

此端口用于上传作品图片列表的 IPFS Hash 信息。

Request Body:

|  參數名   | 必须   |  类型    |    说明    |
|:--------:|:----:|:---------:|:---------:|
| ipfs_hash_list | ✓  | String     |          |
| gid       |    | String     | 原ex站的gid  |
| id        |    | String     | 作品的Hash ID (24字符长)，可以通过 getDetail 这一API 获取到。 |

注意事项：
* 如果一部作品已经存在 IPFS Hash 图片列表，则只有管理员能调用此 API。此时旧的IPFS Hash 信息会被覆盖。

范例：

```javascript
{
  "ipfs_hash_list": ["aaaaaaaaaa", "bbbbbbbbbb"],
  "id" : "5d43fcd769ada8455ce26783"
}
```

Response：

code： 200

```javascript
{
  "success": True
}
```

