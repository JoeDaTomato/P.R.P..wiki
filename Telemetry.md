# Telemetry
## Public Functions
### addData
    inline bool addData(const char* label, float data);
    inline bool addData(const char* label, double data);
    inline bool addData(const char* label, int data);
    inline bool addData(const char* label, unsigned int data);
    inline bool addData(const char* label, char data);
    inline bool addData(const char* label, unsigned char data);
    inline bool addData(const char* label, long data);
    inline bool addData(const char* label, unsigned long data);
    inline bool addData(const char* label, bool data);
    inline bool addData(const char* label, char* data);
    inline bool addData(const char* label, const char* data);
Adds all data entered to the vectors.  Also stores the datatype.  If there is already an entry with the label contained in `label`, it overwrites the data.
Returns `true` if the data is overwritten, and `false` if it is not.
### clearData
    inline bool clearData();
Clears all vectors.  Returns `true` if it is successfully cleared.  Returns `false` otherwise.
### getData()
    inline void* getData(const char* label);
Returns a void pointer to the value at the same index as the value stored at `label`.  Returns a null pointer if it does not exist.  