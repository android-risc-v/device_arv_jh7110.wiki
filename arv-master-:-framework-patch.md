### Avoid PermissionController waiting lockup

Apply following change under  **frameworks/base/**

    services/core/java/com/android/server/policy/PermissionPolicyService.java 
    @@ line 573 @@ public final class PermissionPolicyService extends SystemService {
             final PermissionManagerServiceInternal permissionManagerInternal =
                     LocalServices.getService(PermissionManagerServiceInternal.class);
    -        if (packageManagerInternal.isPermissionUpgradeNeeded(userId)) {
    +        if (false) {
             if (DEBUG) Slog.i(LOG_TAG, "defaultPermsWereGrantedSinceBoot(" + userId + ")");



### Avoid repeative logcat

Apply following change under  **bionic/**

    libc/bionic/system_property_set.cpp
    @@ line 230 @@ int __system_property_set(const char* key, const char* value) {
        if (result != PROP_SUCCESS) {
    -        async_safe_format_log(ANDROID_LOG_WARN, "libc",
    -                "Unable to set property \"%s\" to \"%s\": error code: 0x%x", key, value,
    -                result);
             return -1;


Apply following change under  **system/core/**
 
    init/init.cpp
    @@ line 566 @@ static bool HandleControlMessage(std::string_view message, const std::string& na
        if (service == nullptr) {
    -        LOG(ERROR) << "Control message: Could not find '" << name << "' for ctl." << message
    -                   << " from pid: " << from_pid << " (" << process_cmdline << ")";
            return false;
