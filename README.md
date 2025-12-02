#!/bin/bash

REMOTE_PATH="/var/www/pterodactyl/app/Http/Controllers/Server/ServerController.php"
TIMESTAMP=$(date -u +"%Y-%m-%d-%H-%M-%S")
BACKUP_PATH="${REMOTE_PATH}.bak_${TIMESTAMP}"

echo "🔒 Anti Spy Installation Process for Other Servers..."

if [ -f "$REMOTE_PATH" ]; then
  mv "$REMOTE_PATH" "$BACKUP_PATH"
  echo "📦 Backup Old Files: $BACKUP_PATH"
fi

mkdir -p "$(dirname "$REMOTE_PATH")"
chmod 755 "$(dirname "$REMOTE_PATH")"

cat > "$REMOTE_PATH" << 'EOF'
<?php

namespace Pterodactyl\Http\Controllers\Server;

use Illuminate\Support\Facades\Auth;
use Pterodactyl\Models\Server;
use Pterodactyl\Http\Controllers\Controller;
use Pterodactyl\Repositories\Eloquent\ServerRepository;

class ServerController extends Controller
{
    public function __construct(private ServerRepository $repository)
    {
    }

    /**
     * Anti Intip Server – hanya owner yang boleh membuka server detail.
     */
    public function index(Server $server)
    {
        $user = Auth::user();

        // Super admin (ID 1) bebas melihat siapa saja
        if ($user->id !== 1) {
            $ownerId = $server->owner_id
                ?? $server->user_id
                ?? ($server->owner?->id ?? null)
                ?? ($server->user?->id ?? null);

            if ($ownerId === null) {
                abort(403, 'Akses ditolak: owner server tidak ditemukan.');
            }

            if ($ownerId !== $user->id) {
                abort(403, 'Akses ditolak: Anda tidak memiliki izin untuk melihat server ini. 𝗣𝗿𝗼𝘁𝗲𝗰𝘁 𝗕𝘆 @𝗛𝘂𝗺𝗮𝗻𝗻𝗻𝗰𝗲𝗸𝗼');
            }
        }

        return view('server.index', [
            'server' => $server,
        ]);
    }
}
EOF

chmod 644 "$REMOTE_PATH"

echo "✅ Protect anti-peep has been successfully installed on your panel/VPS!"
echo "📄 File: $REMOTE_PATH"
echo "🗂 Backup: $BACKUP_PATH"
echo "🔒 Users can only see their own servers."
