const { Client, GatewayIntentBits, PermissionsBitField } = require("discord.js");
const client = new Client({
    intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildMembers,
        GatewayIntentBits.GuildMessages,
        GatewayIntentBits.MessageContent,
        GatewayIntentBits.GuildBans
    ]
});

// ███ BOT AKTİF
client.on("ready", () => {
    console.log(`Koruma V1 Aktif → ${client.user.tag}`);
    client.user.setActivity("Koruma V1 | Anti-Nuke");
});

// ███ BASİT KOMUTLAR (!ping, !ban, !kick, !clear)
client.on("messageCreate", async (msg) => {
    if (!msg.guild || msg.author.bot) return;
    const args = msg.content.split(" ");
    const cmd = args.shift().toLowerCase();

    // !ping
    if (cmd === "!ping") {
        return msg.reply("🏓 Pong! Koruma V1 aktif.");
    }

    // !ban @kişi
    if (cmd === "!ban") {
        if (!msg.member.permissions.has(PermissionsBitField.Flags.BanMembers))
            return msg.reply("⛔ Ban yetkin yok.");

        const user = msg.mentions.members.first();
        if (!user) return msg.reply("Kimi banlayayım?");

        user.ban({ reason: "Koruma V1 Ban" });
        msg.channel.send(`🚫 ${user.user.tag} banlandı!`);
    }

    // !kick @kişi
    if (cmd === "!kick") {
        if (!msg.member.permissions.has(PermissionsBitField.Flags.KickMembers))
            return msg.reply("⛔ Kick yetkin yok.");

        const user = msg.mentions.members.first();
        if (!user) return msg.reply("Kimi atayım?");
        
        user.kick("Koruma V1 Kick");
        msg.channel.send(`👢 ${user.user.tag} sunucudan atıldı!`);
    }

    // !clear 1-100
    if (cmd === "!clear") {
        if (!msg.member.permissions.has(PermissionsBitField.Flags.ManageMessages))
            return msg.reply("⛔ Mesaj silme yetkin yok.");

        const amount = parseInt(args[0]);
        if (!amount || amount < 1 || amount > 100)
            return msg.reply("1-100 arası bir sayı gir!");

        await msg.channel.bulkDelete(amount);
        msg.channel.send(`🧹 ${amount} mesaj silindi!`).then(m => setTimeout(() => m.delete(), 3000));
    }
});

// ███ ANTI-NUKE SİSTEMİ
// Kanal silme → engelle
client.on("channelDelete", async (channel) => {
    const logs = await channel.guild.fetchAuditLogs({ type: 12 });
    const entry = logs.entries.first();
    if (!entry) return;

    const yapan = entry.executor;

    try {
        // Yetki yoksa BANLA
        const member = await channel.guild.members.fetch(yapan.id);
        if (member.id === channel.guild.ownerId) return;
        member.ban({ reason: "Koruma V1 Anti-Nuke | Kanal Silme" });

        await channel.guild.channels.create({
            name: channel.name,
            type: channel.type
        });

        console.log(`ANTI-NUKE: ${yapan.tag} banlandı (kanal sildi)`);
    } catch (err) {
        console.log("Hata:", err);
    }
});

// Rol silme → engelle
client.on("roleDelete", async (role) => {
    const logs = await role.guild.fetchAuditLogs({ type: 32 });
    const entry = logs.entries.first();
    if (!entry) return;

    const yapan = entry.executor;

    try {
        const member = await role.guild.members.fetch(yapan.id);
        if (member.id === role.guild.ownerId) return;

        member.ban({ reason: "Koruma V1 Anti-Nuke | Rol Silme" });

        await role.guild.roles.create({
            name: role.name,
            permissions: role.permissions,
            color: role.color
        });

        console.log(`ANTI-NUKE: ${yapan.tag} banlandı (rol sildi)`);
    } catch (err) {
        console.log(err);
    }
});

client.login("BOT_TOKEN_BURAYA");
