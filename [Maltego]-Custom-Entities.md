# cmlh.affiliation.Gravatar
The `cmlh.affiliation.Gravatar` entity represents an e-mail address or MD5 hash submitted to ["_Profile Requests_"](https://gravatar.com/site/implement/profiles/).

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Affiliation - Gravatar_ | _Membership of the Gravatar social network_ | `cmlh.affiliation.Gravatar` | `maltego.affiliation` | `cmlh` -> `Gravatar` |

| Category |
| --- |
| _Social Network_ |

| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `username` | `String` | `Checked`  | `Unchecked` | _Username_ |  | _beau_ | _beau_ |
| `hash.md5` | `String` | `Checked`  | `Unchecked` | _MD5 Hash_ |  | _205e460b479e2e5b48aec07710c08d50 _ | _205e460b479e2e5b48aec07710c08d50 _ |

## Inherited
| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `person.name` | `String` | `Unchecked`  | `Unchecked` | _Name_ |  | _Beau Lebens_ | _Beau Lebens_ |
| `affiliation.network` | `String` | `Unchecked`  | `Unchecked` | _Network_ | | _Gravatar_ | _Gravatar_ | 
| `affiliation.uid` | `String` | `Unchecked`  | `Unchecked` | _UID_ | | _beau_ | _beau_ |
| `affiliation.profile-url` | `String` | `Unchecked`  | `Unchecked` | _Profile URL_ | | http://gravatar.com/beautesting1blog | http://gravatar.com/beautesting1blog |  


| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Gravatars_     | `Checked`  |
