void __stdcall HidD_GetHidGuid(
  _Out_ LPGUID HidGuid
);

HDEVINFO SetupDiGetClassDevs(
  _In_opt_ const GUID   *ClassGuid,
  _In_opt_       PCTSTR Enumerator,
  _In_opt_       HWND   hwndParent,
  _In_           DWORD  Flags
);

BOOL SetupDiEnumDeviceInterfaces(
  _In_           HDEVINFO                  DeviceInfoSet,
  _In_opt_       PSP_DEVINFO_DATA          DeviceInfoData,
  _In_     const GUID                      *InterfaceClassGuid,
  _In_           DWORD                     MemberIndex,
  _Out_          PSP_DEVICE_INTERFACE_DATA DeviceInterfaceData
);

BOOL SetupDiGetDeviceInterfaceDetail(
  _In_      HDEVINFO                         DeviceInfoSet,
  _In_      PSP_DEVICE_INTERFACE_DATA        DeviceInterfaceData,
  _Out_opt_ PSP_DEVICE_INTERFACE_DETAIL_DATA DeviceInterfaceDetailData,
  _In_      DWORD                            DeviceInterfaceDetailDataSize,
  _Out_opt_ PDWORD                           RequiredSize,
  _Out_opt_ PSP_DEVINFO_DATA                 DeviceInfoData
);