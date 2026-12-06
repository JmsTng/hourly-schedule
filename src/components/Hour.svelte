<script lang="ts">
    let time: Number = 0;
    let activity: string = $state("");

    let setActivity = (event) => {
      activity = event.key;
    }
</script>

<span>{time} | <input type="text" onkeyup={setActivity} placeholder="the next big thing!" text={activity}></span>