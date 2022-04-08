# Manual py-redisrollforward (linked)

The py-redisrollforward process (actually: several processes on different servers) is a continuous backup mechanism for Redis data changes It uses the redis native Append-Only File [http://redis.io/topics/persistence|AOF](http://redis.io/topics/persistence|AOF) for this.

It enables developers or sysadmins to roll forward a redis database to a specific point in time (for troubleshooting and data recovery purposes).

The complete mechanism is checked continuously by a ''roundtrip'' check, which actually updates a small piece of live data (with GUID) and waits for its return in the backup file contents.

# Quick instructions
## Create a new aof_read 
- Create the json and ini file in /amber_fluxconfig/redisaof
- Add the ini file to the makelinks script
- Push
- on the server, as sudo -i
  - run the makelinks script 
    - Check: ls -ltr /etc/supervisor/conf.d (check with mc -c for invalid symlinks)
  - supervis
    - reread
    - update
    - done, More info here: http://www.onurguzel.com/supervisord-restarting-and-reloading/

===== Check if py-redisrollforward and its roundtrip check is running and doing what it should   =====
  - Log in at srv-baspas
  - Enter the following command: <code bash>
# Find all files written to in the last 30 minutes
# The command will take 2 to 5 minutes to complete (thousands of files).
 find /misc/backup/redis_aof/. -type f -mmin -30 -ls
</code>
    - Note: the interval for the check is hardcoded in ''redis_aof_roundtripcheck.py'': <code python>
INTERVAL_TIME_SEC  = 900 # 15 minutes  
WAITTIME_CHECK_SEC = 60  # 1  minute 
</code> , with a pausetimewindow configured in ''aof_roundtripcheck_srv-baspas.json'': <code json>
  "pausetimewindow"       : "01:45-02:30", 
  "pausetimewindow.doc"   : "During this time window the roundtripcheck is automatically paused (needed during an AOF rewrite). An example of a start & end time setting: 01:45-02:30. The time format is %H:%M.", 
</code>
  - The output of the ''find'' command should be similar to the following listing: <file>
5607707    1 -rw-rw-r--  1 root      system         103 Oct 30 21:29 /misc/backup/redis_aof/./192.168.4.208/2016-10-30/azbp_14130__2016-10-30_02-00-01_-_2016-10-30_21-29-30__000001_000001.lz4
5607722    1 -rw-rw-r--  1 root      system         149 Oct 30 21:40 /misc/backup/redis_aof/./192.168.4.208/2016-10-30/dwan#fxbi_14145__2016-10-30_02-00-01_-_2016-10-30_21-40-47__000001_000001.lz4
5607721    1 -rw-rw-r--  1 root      system         434 Oct 30 21:40 /misc/backup/redis_aof/./192.168.4.208/2016-10-30/dwan_14143__2016-10-30_02-01-12_-_2016-10-30_21-40-46__000001_000001.lz4
</file>
    - Note that ''azbp_14130'' , ''dwan#fxbi_14145'', and ''dwan_14143'' should all be present (at least 1 per interval, could be many many more). These instances correspond with the ''aof_roundtripcheck_srv-baspas.json'' configuration.
    - If all three are there: all is running fine. Any errors most probably were temporary network hickups or downtime and have been fixed automatically. Otherwise: look deeper into this wiki.

===== Stop daemons and cleanup logfiles of all redis aof_read processes on srv-flux-live-01 =====
<code>
sudo supervisorctl -c /etc/supervisor/supervisord.conf status
sudo supervisorctl -c /etc/supervisor/supervisord.conf stop all
sudo supervisorctl -c /etc/supervisor/supervisord.conf status
# Check logging
find /var/lib/redis -type f -name "redis_aof_read*.log" -ls
# Cleanup redis work directories
sudo find /var/lib/redis -type f \( -name "aof_read_*.dat*" -o -name "redis_aof_read*.log" \) -ls -exec rm -f {} \;
# Optionally cleanup *.rdb files in all redis work directories
sudo find /var/lib/redis -type f -name "*dump*.rdb" -ls -exec rm -f {} \;
</code>
===== Start all redis aof_read daemons on srv-flux-live-01 =====
<code>
# Cleanup redis work directories
sudo find /var/lib/redis -type f \( -name "aof_read_*.dat*" -o -name "redis_aof_read*.log" \) -ls -exec rm -f {} \;
# Optionally cleanup *.rdb files in all redis work directories
sudo find /var/lib/redis -type f -name "*dump*.rdb" -ls -exec rm -f {} \;
# Start AOF read instances
sudo supervisorctl -c /etc/supervisor/supervisord.conf status
sudo supervisorctl -c /etc/supervisor/supervisord.conf start all
sudo supervisorctl -c /etc/supervisor/supervisord.conf status
# Check logging
find /var/lib/redis -type f -name "redis_aof_read*.log" -ls
</code>


====== Overview available clients/servers ======

{{:baspas:dev:amber:dev:ontwikkelen:qxflux:doc_py-redisrollfoward_servers.png?500|}}
===== Process control configuration =====

^ Name                   ^type          ^ Server           ^ Process Control System  ^
| redis_aof_read           | client        | srv-flux-live-01 | supervisord             |
| redis_aof_funnel         | server        | srv-baspas       | .sh start script        |
| redis_aof_reconstruct    | server        | srv-baspas       | .sh start script        |
| redis_aof_recreate       | client/server | srv-flux-dev-01  | supervisord             |
| redis_aof_roundtripcheck | standalone    | srv-baspas       | .sh start script        |


====== AOF rollforward configuration tips ======

A redis aof client or server instance always needs to be instantiatedd with a configuration file. These configuration files are located in the amber_fluxconfig project. See [[eclipse:///openfile? workspace=AmberEclipse&editor=default&window=1&line=0&offset=0&project=amber_fluxconfig&path=redisaof |a py-redisrollforward config]] for configuration examples

  * Choose a port number that is outside of the dynamic port range of the os. On Linux, you can see this by: <code>
cat /proc/sys/net/ipv4/ip_local_port_range
32768   61000
</code> Also see: [[http://stackoverflow.com/a/924337/2759336]]

====== Controlling AOF rollforward processes with Supervisord ======

===== redis_aof_read (srv-flux-live-01) =====

The aof_read daemon processes are now (MK 2015Q2) only running on ''srv-flux-live-01''. We are controlling these daemon processes with **supervisord**.

  * Start the Supervisord client
  * <code> sudo supervisorctl -c /etc/supervisor/supervisord.conf </code> 
  * Supervisord process state
  * <code>aof_read_srv-flux-live-01_azbp_14130        RUNNING   pid 14118, uptime 29 days, 0:15:56
aof_read_srv-flux-live-01_dwan#fxbi_14145   RUNNING   pid 14116, uptime 29 days, 0:15:56
aof_read_srv-flux-live-01_dwan_14143        RUNNING   pid 14117, uptime 29 days, 0:15:56</code>
  * Restart a daemon instance. **Note: restart does not reread config files of supervisord itself. For that, see reread and update.** <sub>supervisorctl</sub>
  * <code>restart aof_read_srv-flux-live-01_azbp_14130</code>
  * For now only the aof_read daemon processes are controlled with Supervisord (MK 2015Q2) Verify this <sub>supervisordctl </sub>
  * <code>status</code>
  * Restart all aof_read daemon processes **Note: restart does not reread config files of supervisord itself. For that, see reread and update.**
  * <code> restartall </code> 
===== redis_aof_recreate (srv-flux-dev-01) =====

The aof_recreate server currently runs on ''srv-flux-dev-01''. With **supervisord** the aof_recreate server can be controlled. 

  * Control the aof_recreate daemon instance on the Linux Server with the help of **supervisorctl**
  * Start supervisorctl
  * <code> sudo supervisorctl -c /etc/supervisor/supervisord.conf </code> 
  * The deamonized process states shown
  * <code>aof_recreate_srv-flux-dev-01     RUNNING   pid 27592, uptime 3:23:02</code>
  * Restart a daemon instance. **Note: restart does not reread config files of supervisord itself. For that, see reread and update.** <sub>supervisorctl</sub>
  * <code>restart aof_recreate_srv-flux-dev-01     RUNNING   pid 27592, uptime 3:23:02</code>
  * For now only the aof_read daemon processes are controlled with Supervisord
  * Check if this is so <sub>supervisordctl </sub>
  * <code>status</code>
  * Restart all aof_read daemon processes **Note: restart does not reread config files of supervisord itself. For that, see reread and update.**
  * <code> restartall </code> 
===== Import supervisorctl control options =====

  * Start **supervisorctl**
  * <code> sudo supervisorctl -c /etc/supervisor/supervisord.conf </code>
  * Read the updated configuration file. This command only updates the changes. It does not restart any of the managed applications, even if their configuration has changed. <sub>supervisorctl</sub>
  * <code> reread </code>
  * (re)starting & updating processes
    * Only add and start one new daemon process 
        * <code>add aof_read_srv-flux-live-01_xdev_14144</code>
    * **OR**
    * Update & restart running processes whose configuration has changed. <sub>supervisorctl</sub>
      * <code>update</code>
    * **Note:** The ''programname'' is configured in the supervisord .ini like ''[program:aof_read_srv-flux-live-01_dwan_14143]''
  * See status of the daemon processes <sub>supervisorctl</sub>
  * <code> status </code>
  * Clear status log files <sub> supervisorctl </sub>
  * <code> clear all </code>
   
===== Supervisord daemon process log file location (Linux servers) =====

  * <code> cd /var/log/supervisor </code>

====== Controlling AOF rollforward processes on srv-baspas ======

===== Starting and stopping the Aof Funnel instance on srv-baspas=====
   
The Redis AOF Funnel is a backup TCP/IP Socket Server located on srv-baspas. This process automatically archives incoming aofchunk data from redis_aof_read instances through socket connections. 

  * Start Redis Aof Funnel
  * <code> sugo /progress/scripts/StartAofFunnelLive.sh</code> 
  * Stop Redis Aof Funnel
    * Is the process alive?
    * <code>ps -ef | grep funnel</code>
    * Then (Het process reageert niet op een sigterm kill signal, Probeer een andere signal) 
    * <code>kill -15 [funnel pid]</code>

===== Starting and stopping the Aof Reconstruct instance on srv-baspas=====
   
Redis Aof Recreate is a aofchunk collector and TCP/IP Socket Server located on srv-baspas. This process automatically collects aofchunks from the aofbackup archive and sends these chunks to the Redis Aof Recreate Server that made the request. 

  * Start Redis Aof Reconstruct
  * <code>sugo $SCRIPTS/StartAofReconstructLive.sh</code> 
  * Stop Redis Aof Reconstruct
    * Is the process alive?
    * <code>ps -ef | grep reconstruct</code>
    * Then (Het process reageert niet op een sigterm kill signal, Probeer een andere signal) 
    * <code>kill -15 [reconstruct pid]</code>

===== Starting and stopping the Aof Roundtripcheck instance on srv-baspas=====

The current followed redis instances are configured in the aof_roundtripcheck_srv-baspas.json config. **Note:** This process is an autostart process on **srv-baspas** and when its crashes AIX will automatically reboot this process.

  - **dwan**
  - **dwan#fxbi**
  - **azbp**

Redis Aof Roundtripcheck is an automatic integration check of targetted aof_read & aof_funnel processes. This process checks if writes to redis instances result in AOF parts written by the aof_funnel. Runs once per 15 minutes (configurable). The roundtripcheck can be setup for one per server (or more for scaling). 

  * Start Redis Aof Roundtripcheck
  * <code>sugo $SCRIPTS/StartAofRoundtripcheckLive.sh</code> 
  * Stop Redis Aof Roundtripcheck
  * <code>sugo $SCRIPTS/StopAofRoundtripcheckLive.sh</code> 

Verbose logging can be enabled or disabled by the presence of a redis_aof_roundtrip_verbose_force.trg trigger file in the //logvoortgang// directory on **srv-baspas**

===== Troubleshooting: Start aof_read clean =====

  * Stop aof_read (zie deze wiki) 
  * Verwijder de .dat bestanden uit de aof_read workdir (zie aof_read*.json config) 
  * Start aof_read (zie deze wiki)  

====== Verbose logging of an AOF rollforward process ======

  * Execute ''touch verbose_force.trg'' file in the log directory of the redis aof instance
  * Restart the redis_aof instance 



====== Running py-redisrollfoward client/server processes as object instances in Python ======

The py-redisrollfoward client/server process types are implemented as classes that can be runned as object instances in a Python interpreter session or program. 

<code python>
from redisrollforward.redis_aof_read        import redis_aof_read  
from redisrollforward.redis_aof_funnel      import redis_aof_funnel
from redisrollforward.redis_aof_reconstruct import redis_aof_reconstruct
from redisrollforward.redis_aof_recreate    import redis_aof_recreate

oRedisAofRead = redis_aof_read('aof_read_config.json')
oRedisAofRead.ClientStart()
#oRedisAofRead.ClientStop()

oRedisAofFunnel = redis_aof_funnel('aof_funnel_config.json')
oRedisAofFunnel.ServerStart()
#oRedisAofFunnel.ServerStop()

oRedisAofReconstruct = redis_aof_reconstruct('aof_reconstruct_config.json')
oRedisAofReconstruct.ServerStart()
#oRedisAofReconstruct.ServerStop()

oRedisAofRecreate = redis_aof_recreate('aof_recreate_config.json')
oRedisAofRecreate.ServerStart()
#oRedisAofRecreate.ServerStop()
</code>

====== redis_aof_read: The status and timestamp files ======
  
The status and timestamp files contain the status of the aof_read process. ''Note: when a clean start of the aof_read needs to be peformed, delete these files.'' 

  * The files are created and updated in the workdir of the aof_read <sub>see a aof_read.json config file</sub>
  * <code>/var/lib/redis/[portnr]</code>
  * The content of a redis instance workdir should look similar like: 
  * <code>
-rw-r--r-- 1 root root    3795752 May 11 01:59 aof_read_timestamps.dat.prev
-rw-r--r-- 1 root root          0 May 11 14:59 redis_aof_read_dwan_14143_2015-05-11.log
-rw-r--r-- 1 root root 2755158900 May 11 15:56 appendonly.aof
-rw-r--r-- 1 root root    2166629 May 11 15:56 aof_read_timestamps.dat
-rw-r--r-- 1 root root         65 May 11 15:56 aof_read_status.dat
</code>

  - The status of the latest transferred timestamped appendonly.aof file portion to the redis_aof_funnel on srv-baspas
     * <code>aof_read_status.dat</code>
    * .dat file content
    * <code>
LastSend 2015-05-11_16-00-44
AmountSent 623
TotalSizeChunk 623
</code>
  - The logged appendonly.aof file size change each second
  - <code>aof_read_timestamps.dat</code>
  * .dat file content
  * <code>
timestamp           start      pos       chunksize
2015-05-11_16-01-41 2756559063 2756560301 1238
2015-05-11_16-01-42 2756560301 2756560863 562
2015-05-11_16-01-43 2756560863 2756560863 0
</code>