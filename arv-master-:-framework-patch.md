### Avoid PermissionController waiting lockup

Apply following change under  **frameworks/base/**

    services/core/java/com/android/server/policy/PermissionPolicyService.java 
    @@ line 573 @@ public final class PermissionPolicyService extends SystemService {
             final PermissionManagerServiceInternal permissionManagerInternal =
                     LocalServices.getService(PermissionManagerServiceInternal.class);
    -        if (packageManagerInternal.isPermissionUpgradeNeeded(userId)) {
    +        if (false) {
             if (DEBUG) Slog.i(LOG_TAG, "defaultPermsWereGrantedSinceBoot(" + userId + ")");

