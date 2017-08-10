<h4>mybatis动态sql案例:jobId为AarrayList集合类型</h4>
<p>
   select 
        *
        from student
    where status = 'NEW' 
        and is_deleted = 'n'
        &lt;if test="null != jobIds and jobIds.size > 0"&gt;
            and id not in
            <foreach collection="jobIds" open="(" close=")" separator="," item="ids">
                #{ids,jdbcType=BIGINT}
            </foreach>
        </if>
</p>