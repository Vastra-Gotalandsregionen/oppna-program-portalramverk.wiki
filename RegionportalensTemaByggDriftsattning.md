



# Regionportalens tema f?r Liferay Portal 

F?r att se hur portlets mm kommer att se ut n?r man anv?nder portalen ?r det l?mpligt att ?ven under utveckling anv?nda sig av regionportalens tema.

Om du inte vill vidareutveckla temat utan enbart anv?nda temat s? kommer det inom kort finnas m?jlighet att [ladda ner](https://github.com/Vastra-Gotalandsregionen//oppna-program-portalramverk/downloads/list ) en f?rdig utg?va av temat. Teman i Liferay Portal har samma struktur som en Java EE-webbapplikation vilket g?r att temat distribueras som en WAR-fil.

# Utcheckning av Tema f?r Eclipse 

F?r att kunna redigera temats filer i Eclipse, g?r enligt nedan:

 1.  L?gg till "subversionrepositoryt" https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/raw/gh-pages/trunk/vgr-theme/
 1.  ?ppna "perspektivet" (eng. perspective) "SVN Repository exploring" (Window->Open Perspective->SVN Repository exploring)
 1.  H?gerklicka p? repositoryt i vyn (eng. view) "SVN Repositories".
 1.  V?lj "Check out" i h?gerklicksmenyn och d? f?r du projektet "vgr-theme" i ditt workspace.
 1.  Modifiera "build.properties.template" enligt nedan.

# Utveckling av temat 

 1.  [Checka ut](https://github.com/Vastra-Gotalandsregionen//oppna-program-portalramverk/source/checkout ) [k?llkod](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/raw/gh-pages/trunk/vgr-theme ).
 1.  Anpassa temats ant-konfiguration:
   1.  Utg? fr?n build.properties.template (som finns inuti .../liferay-vgr-theme)
   1.  Skapa en build.username.properties-fil, ers?tt username med ditt anv?ndarnamn (som du ?r inloggad med p? datorn). Denna nya fil vill du troligen inte checka in s? l?gg d?rf?r till den i svn.ignore
   1.  ?ndra app.server.dir s? att den pekar p? din Liferay-installation. Exempel: app.server.dir=/home/username/program/liferay-portal-5.2.3/tomcat-6.0.18/ eller i MS Windows-milj? exempelvis C:/program/liferay-portal-5.2.3/tomcat-6.0.18/.
   1.  F?r att drifts?tta p? en extern portalserver i n?tverket (eng. hot deploy), ?ndra ?ven hotdeploy.scp.path. Exempel: hotdeploy.scp.path=username:password@liferayServer.domain.tld:deployDirRelativeToUsernamesHomeDir/
 1.  Drifts?ttning av temat. K?r kommandot "ant" i katalogen "vgr-theme":
   1.  Lokalt: Target "deploy-local" (standard, s? det g?r att utel?mna "target" vid bygget)
   1.  Externt: Target "deploy-remote"