| File | Class Extension | Class | Specification | Throw Exceptions |
|------|-----------------|-------|---------------|------------------|
| DecentralizedDB.java | AbstractHandler | DecentralizedDB | shall set system properties collected from a specified file [sqlaccess.properties] |  |
|  | AbstractHandler | DecentralizedDB | shall boot up the server listening to a specified port number | Exception |
|  | AbstractHandler | DecentralizedDB | shall handle HTTP POST requests by transferring the request to the 'Dispatcher' as a 'DecentralizedDBRequest' instance | IOException, ServerletException |
| DecentralizedDBRequest.java |  | DecentralizedDBRequest | 'shall be a container class to store necessary data from the HTTP POST request |  |
|  |  | DecentralizedDBRequest | shall contain the method/action requested |  |
|  |  | DecentralizedDBRequest | shall contain the username |  |
|  |  | DecentralizedDBRequest | shall contain the secret key |  |
|  |  | DecentralizedDBRequest | shall contain the filename |  |
|  |  | DecentralizedDBRequest | shall contain the file data |  |
| DecentralizedDBResponse.java |  | DecentralizedDBResponse | shall be a container class of data in response to the HTTP POST request |  |
|  |  | DecentralizedDBResponse | shall contain the method of the request |  |
|  |  | DecentralizedDBResponse | shall contain a generic data string |  |
|  |  | DecentralizedDBResponse | shall contain a generic list |  |
|  |  | DecentralizedDBResponse | shall be able to build a JSON object from its containing data |  |
| Dispatcher.java |  | Dispatcher | shall direct supported method requests to the Reno server |  |
|  |  | Dispatcher | shall throw a 'BadRequest' exception for methods that do not match supported method names | BadRequest, EncryptionError, FileNotFoundError, JailCellServerError |
| Reno.java |  | Reno | shall respond with a list of all filenames owned by the requesting user for 'listAll' | BadRequest |
|  |  | Reno | shall respond with the specified file's content owned by the requesting user for 'read' | BadRequest, EncryptionError, FileNotFoundError, JailCellServerError |
|  |  | Reno | shall add new or overwrite existing file's encrypted data owned by the requesting user for 'write'. No support for text editing | BadRequest, EncryptionError, FileNotFoundError, JailCellServerError |
|  |  | Reno | shall delete a specified file owned by the requesting user for 'delete' | BadRequest, FileNotFoundError, JailCellServerError |
|  |  | Reno | on write, shall randomly order encrypted fileblocks of the specified file data to store in randomly selected Jail Cells provided the keys | JailCellServerError |
|  |  | Reno | shall retrieve all fileblocks from Jail Cells with provided keys | JailCellServerError |
|  |  | Reno | shall thread iterative Jail Cell process for 'write', 'delete', and 'read' |  |
| JailCellAccess.java |  | JailCellAccess | shall provde a set of 'JailCellInfo' containing all the associated ip and url in the Jail Cell Access table | SQLException |
| JailCellInfo.java |  | JailCellInfo | 'shall be a container class to store necessary data about a Jail Cell, which is the cell itself |  |
|  |  | JailCellInfo | shall contain the ip |  |
|  |  | JailCellInfo | shall contain the url |  |
| DataManipulator.java |  | DataManipulator | shall divide the provided file content into a predefined number of chunks |  |
|  |  | DataManipulator | shall create an ordering scheme for a specified number of fileblocks |  |
|  |  | DataManipulator | shall encrypt each chunk of the file content in the fileblocks | EncryptionError |
|  |  | DataManipulator | shall create a set of access keys for all the fileblocks of a specified file owned by a user. |  |
|  |  | DataManipulator | shall reconstruct a file from a set of fileblocks | EncryptionError |
| FileBlock.java |  | FileBlock | shall be a container class for a chunk of a file |  |
|  |  | FileBlock | shall contain its order in the file |  |
|  |  | FileBlock | shall contain an encrypted chunk of the file's content |  |
| FileData.java |  | FileData | shall be a container class for a file's data |  |
|  |  | FileData | shall contain the filename |  |
|  |  | FileData | shall contain the size of the file in fileblocks |  |
| FileTable.java |  | FileTable | shall manage the file table in the database |  |
|  |  | FileTable | shall update existing files or insert new files into the table owned by the specified user |  |
|  |  | FileTable | shall retrieve all files in the table associated with a specified user | SQLException |
|  |  | FileTable | shall retrieve a specified file in the table associated with a specified user | SQLException |
|  |  | FileTable | shall remove a specified file in the table associated with a specified user | SQLException |
|  |  | FileTable | shall remove all files in the table associated with a specified user in addition to the user itself | SQLException |
|  |  | FileTable | shall verify the existence of a specified file in the table under a specified user | SQLException |
| CryptoBlock.java |  | CryptoBlock | shall encrypt a chunk of file content provided the secret key | Exception |
|  |  | CryptoBlock | shall decrypt a chunk of encrypted file content provided the secret key | Exception |
| Hasher.java |  | Hasher | shall generate a secret key used to encrypt data from the user |  |
|  |  | Hasher | shall generate a block key for a specified file's fileblock |  |
| HttpUtility.java |  | HttpUtility | shall be able to make an HTTP POST request to a target Jail Cell disregarding the response | JailCellServerError |
|  |  | HttpUtility | shall be able to make an HTTP POST request to a target Jail Cell returning the response data in JSON format | JailCellServerError |
|  |  | HttpUtility | shall convert data from an input stream into a string | IOException |
| SqlAccess |  | SqlAccess | shall provide an SQL connection to the database using system properties | SQLException |
| Validations.java |  | Validations | shall confirm the validity of a provided username | BadRequest |
|  |  | Validations | shall confirm the validity of a provided secret key | BadRequest |
| Constants.java |  | Constants | shall contain all constants |  |
| DecentralizedDBError.java |  | DecentralizedDBError | class of all Decentralized Database errors |  |
| BadRequest.java |  | BadRequest | (400) raised for bad DecentralizedDB requests |  |
| EncryptionError.java |  | EncryptionError.java | (500) raised when encountering encryption issues |  |
| FileNotFoundError.java |  | FileNotFoundError | (404) raised when searching for nonexistent files |  |
| JailCellServerError.java |  | JailCellServerError | (500) raised when encountering Jail Cell issues |  |