This is a template of how to initialize the ICIniFile class.

<source lang="cpp">
ICIniFile* ini_custom;
static const wchar_t ini_custom_str[] = L"custom.ini";

static const wchar_t ini_custom_data_str[] = L"data";

static const wchar_t str1_0[] = L"1.0";
static const wchar_t str1_1[] = L"1.1";

CNATIVE dllAPI toggle EXTOnEAOLoad() {
    ini_custom = getICIniFile();
    if (!ini_custom)
        return EAOFAIL;
    if (!ini_custom->Open(ini_custom_str)) {  //Open file if existed.
        if (ini_custom->Create(ini_custom_str))  //Attempt to create file + generate directory if needed.
            if (ini_custom->Open(ini_custom_str))  //Re-attempt to open file after creation.
                goto success_init_ini_custom;
        ini_custom->Release();  //If still unable to open file stream, this will release the allocate ICIniFile class from this plugin.
        return EAOFAIL;
    }
    success_init_ini_custom:

    if (!ini_custom->ValueExist(str1_0, ini_custom_data_str))
        ini_custom->ValueSet(str1_0, L"This is data #1.", ini_custom_data_str);
    if (!ini_custom->ValueExist(str1_1, ini_custom_data_str))
        ini_custom->ValueSet(str1_1, L"This is data #2.", ini_custom_data_str);

    ini_custom->Save();  //Save to file.
    ini_custom->Close(); //Close the file stream. It's not necessary to keep the file stream open.
    return EAOCONTINUE;
}
CNATIVE dllAPI void EXTOnEAOUnload() {
    ini_custom->Release();  //Release the allocate ICIniFile class from this plugin. NOTICE: This is required in order to prevent memory leaks!
}
</source>